+++
title = "Ejemplo práctico de bloqueo pesimista en MySQL"
description = "Numeración de facturas correlativa por país con SELECT ... FOR UPDATE en MySQL 8: paso a paso con dos sesiones, cómo ver quién bloquea y cómo evitar esperas largas."
date = "2018-07-08"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/bloqueo-pesimista.html", "/posts/mysql-bloqueo-pesimista/"]
+++

El bloqueo pesimista tiene mala fama, y en general con razón: en la mayoría de los casos el [bloqueo optimista](/blog/bloqueos-optimistas-pesimistas-mysql/) es mejor opción. Pero hay situaciones en las que necesitas que **una sola sesión** trabaje con un dato y que el resto espere su turno. Para usarlo bien hay que entender cómo funciona, y la mejor forma es verlo con dos sesiones en paralelo.

Antes de empezar, las condiciones:

- La tabla debe usar **InnoDB**, que bloquea a nivel de fila.
- El bloqueo solo vive **dentro de una transacción** (`START TRANSACTION` … `COMMIT`). Con *autocommit* y sin transacción explícita, se libera nada más terminar la sentencia.
- La espera por un bloqueo tiene un **límite**: `innodb_lock_wait_timeout`, 50 segundos por defecto.

## Cuándo tiene sentido

Cuando varias instancias de la misma aplicación compiten por el mismo registro y el resultado depende del orden: la primera en llegar debe tener el control y las demás deben esperar para trabajar con el valor actualizado. Dos ejemplos:

1. **Numeración correlativa**: cada país tiene su propia serie de facturas (1, 2, 3…), sin huecos ni duplicados, aunque se emitan facturas desde muchos servidores a la vez.
2. **Evitar un doble cobro** en una pasarela de pagos: solo un proceso puede pasar un pedido de "pendiente" a "cobrando". Aquí cuidado: si mantienes el bloqueo mientras esperas la respuesta del banco, cualquier lentitud del banco se convierte en esperas y errores en tu base de datos. Es mejor bloquear solo para cambiar el estado, confirmar, y llamar al banco fuera de la transacción.

Voy a desarrollar el primero.

## Por qué el `MAX() + 1` no funciona

La primera idea suele ser calcular el siguiente número con la última factura del país:

```sql
SELECT MAX(number) + 1 FROM invoices WHERE country = 'US';
-- y luego INSERT con ese número
```

Si dos sesiones ejecutan esto a la vez, las dos leen el mismo máximo y calculan el mismo número. Con un índice único una de ellas falla; sin él, tienes dos facturas con el mismo número. Bloquear con `FOR UPDATE` la fila de la factura que estás creando tampoco ayuda: cada sesión bloquea **su** fila, y el cálculo del máximo sigue sin protección.

La solución es tener **un único registro que represente la serie** de cada país y bloquear ese.

## Preparar el ejemplo

```sql
CREATE DATABASE test CHARACTER SET utf8mb4;
USE test;

CREATE TABLE invoice_sequences (
  country     CHAR(2)      NOT NULL PRIMARY KEY,
  last_number INT UNSIGNED NOT NULL
);

CREATE TABLE invoices (
  id      BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  user_id INT UNSIGNED    NOT NULL,
  country CHAR(2)         NOT NULL,
  number  INT UNSIGNED    NOT NULL,
  UNIQUE KEY uk_country_number (country, number)
);

INSERT INTO invoice_sequences VALUES ('ES', 1), ('VE', 1), ('US', 1);
INSERT INTO invoices (user_id, country, number)
VALUES (1, 'ES', 1), (2, 'VE', 1), (3, 'US', 1);
```

El índice único `(country, number)` es la red de seguridad: aunque algo falle en la lógica, la base de datos nunca aceptará dos facturas con el mismo número en el mismo país.

## Paso a paso con dos sesiones

Abre dos consolas de MySQL. El nivel de aislamiento por defecto, `REPEATABLE READ`, sirve; con `READ COMMITTED` el resultado es el mismo, porque las lecturas con bloqueo siempre leen la última versión confirmada.

**Sesión 1**: bloquea la serie de EE. UU. y calcula el siguiente número.

```sql
START TRANSACTION;
SELECT last_number + 1 INTO @n
  FROM invoice_sequences
 WHERE country = 'US'
   FOR UPDATE;

SELECT @n;  -- 2
```

**Sesión 2**: intenta lo mismo.

```sql
START TRANSACTION;
SELECT last_number + 1 INTO @n
  FROM invoice_sequences
 WHERE country = 'US'
   FOR UPDATE;
-- se queda esperando...
```

La sesión 2 no puede continuar hasta que la 1 termine. Mientras tanto, una factura de España o Venezuela se emitiría sin esperar, porque bloquea otra fila.

**Sesión 1**: crea la factura, actualiza la serie y confirma.

```sql
INSERT INTO invoices (user_id, country, number) VALUES (4, 'US', @n);
UPDATE invoice_sequences SET last_number = @n WHERE country = 'US';
COMMIT;
```

En ese momento la sesión 2 se desbloquea y su `SELECT` lee el valor ya confirmado: `@n` vale 3. Termina igual:

```sql
INSERT INTO invoices (user_id, country, number) VALUES (5, 'US', @n);
UPDATE invoice_sequences SET last_number = @n WHERE country = 'US';
COMMIT;
```

Resultado: facturas 2 y 3, sin duplicados ni huecos.

## Ver quién bloquea a quién

Mientras la sesión 2 está esperando, desde una tercera consola puedes ver la situación. En MySQL 8.0:

```sql
SELECT wait_age, waiting_pid, waiting_query, blocking_pid, blocking_query
  FROM sys.innodb_lock_waits;
```

Y el detalle de cada bloqueo:

```sql
SELECT object_name, index_name, lock_type, lock_mode, lock_status, lock_data
  FROM performance_schema.data_locks;
```

Verás un bloqueo `X` concedido (`GRANTED`) a la sesión 1 sobre la fila `'US'` y otro igual en espera (`WAITING`) para la sesión 2. Si la sesión 1 se ha quedado colgada, `sys.innodb_lock_waits` incluso te da la sentencia `KILL` para liberarla en la columna `sql_kill_blocking_connection`.

## El tiempo de espera

Si la sesión 1 tarda más de `innodb_lock_wait_timeout` segundos en confirmar, la sesión 2 recibe:

```text
ERROR 1205 (HY000): Lock wait timeout exceeded; try restarting transaction
```

Ojo: por defecto **solo se deshace la sentencia que esperaba, no la transacción completa** (salvo que actives `innodb_rollback_on_timeout`). La aplicación debe hacer `ROLLBACK` y reintentar.

Puedes ajustar la espera por sesión, o no esperar en absoluto con las opciones que añadió MySQL 8.0:

```sql
SET SESSION innodb_lock_wait_timeout = 5;

-- Falla al instante si la fila está bloqueada
SELECT ... FOR UPDATE NOWAIT;

-- Ignora las filas bloqueadas (útil para colas de trabajo)
SELECT ... FOR UPDATE SKIP LOCKED;
```

## Una variante más corta

Si solo necesitas el número, puedes hacer el incremento y la lectura en una sola sentencia con un truco de `LAST_INSERT_ID(expr)`:

```sql
START TRANSACTION;
UPDATE invoice_sequences
   SET last_number = LAST_INSERT_ID(last_number + 1)
 WHERE country = 'US';
SET @n = LAST_INSERT_ID();
INSERT INTO invoices (user_id, country, number) VALUES (4, 'US', @n);
COMMIT;
```

El `UPDATE` bloquea la fila igual que el `FOR UPDATE` y deja el nuevo valor en `LAST_INSERT_ID()`, sin necesidad de un `SELECT` previo. Guárdalo en una variable antes del `INSERT`, porque el `AUTO_INCREMENT` de `invoices` lo sobrescribe. `LAST_INSERT_ID()` es por conexión, así que otras sesiones no interfieren.

## Conclusión

El bloqueo pesimista es la herramienta correcta cuando el orden importa, como en una numeración correlativa, siempre que:

- Bloquees **un único registro bien elegido** y no un rango grande.
- La transacción sea **corta**: nada de llamadas a servicios externos ni esperas al usuario con el bloqueo puesto.
- La aplicación sepa **reintentar** ante un *timeout* o un *deadlock*.

Para todo lo demás, empieza por el bloqueo optimista.
