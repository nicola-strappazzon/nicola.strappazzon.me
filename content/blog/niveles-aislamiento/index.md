+++
title = "MySQL y los niveles de aislamiento"
description = "Qué hace cada nivel de aislamiento en InnoDB, qué fenómenos evita, cómo afecta a la replicación y al rendimiento, y cuál elegir en MySQL 8."
date = "2015-01-24"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/niveles-aislamiento.html", "/posts/niveles-aislamiento/"]
+++

El nivel de aislamiento decide **qué ve una transacción de lo que están haciendo las demás**. Es la "I" de ACID y uno de los parámetros que más influyen en el comportamiento de una base de datos con concurrencia: con poco aislamiento lees datos inconsistentes; con demasiado, las transacciones se bloquean entre sí y el rendimiento cae.

No hay un nivel "mejor". Hay que entender qué garantiza cada uno y elegir según lo que necesita la aplicación.

## Los fenómenos que queremos evitar

El estándar SQL define los niveles a partir de tres problemas de lectura:

- **Lectura sucia**: lees cambios de otra transacción que todavía no ha hecho `COMMIT` (y que puede hacer `ROLLBACK`).
- **Lectura no repetible**: lees la misma fila dos veces dentro de una transacción y obtienes valores distintos, porque otra transacción la modificó y confirmó entre medias.
- **Lectura fantasma**: repites una consulta por rango y aparecen (o desaparecen) filas que otra transacción insertó o borró entre medias.

| Nivel              | Lectura sucia | Lectura no repetible | Lectura fantasma |
|--------------------|---------------|----------------------|------------------|
| `READ UNCOMMITTED` | Posible       | Posible              | Posible          |
| `READ COMMITTED`   | No            | Posible              | Posible          |
| `REPEATABLE READ`  | No            | No                   | Posible (*)      |
| `SERIALIZABLE`     | No            | No                   | No               |

(*) Es lo que permite el estándar. InnoDB va más allá, como explico abajo.

El estándar es común a los motores relacionales, pero no todos implementan los cuatro niveles ni lo hacen igual. PostgreSQL, Oracle y SQL Server usan `READ COMMITTED` por defecto; **MySQL con InnoDB usa `REPEATABLE READ`**.

## Los cuatro niveles en InnoDB

### READ UNCOMMITTED

Los `SELECT` leen la última versión de cada fila, esté confirmada o no. Es decir, permite **lecturas sucias**. En la práctica casi no tiene uso: el ahorro de rendimiento frente a `READ COMMITTED` es mínimo y pierdes cualquier garantía sobre lo que lees.

### READ COMMITTED

Solo ves datos confirmados, así que no hay lecturas sucias. Cada `SELECT` dentro de la transacción usa **su propia instantánea**, tomada en el momento de ejecutarlo. Por eso, si repites la misma consulta, puede devolver resultados distintos: **lectura no repetible**.

Además, en este nivel InnoDB apenas usa *gap locks* (bloqueos sobre los huecos entre registros de un índice), solo para comprobar claves foráneas y duplicados. Menos bloqueos significa menos esperas y menos *deadlocks*, y por eso es un nivel muy usado en sistemas OLTP con mucha concurrencia.

### REPEATABLE READ (por defecto en MySQL)

La transacción trabaja con **una única instantánea**, que se crea en la primera lectura de la transacción (no en el `START TRANSACTION`, salvo que uses `START TRANSACTION WITH CONSISTENT SNAPSHOT`). Todas las lecturas siguientes ven los datos tal como estaban en ese momento, aunque otras transacciones confirmen cambios después. Así se evita la lectura no repetible.

Respecto a los fantasmas, InnoDB los evita de dos formas:

- Las **lecturas consistentes** (un `SELECT` normal) leen de la instantánea, así que no ven filas nuevas.
- Las **lecturas con bloqueo** (`SELECT ... FOR UPDATE`, `SELECT ... FOR SHARE`, `UPDATE`, `DELETE`) usan *next-key locks*, que bloquean el registro y el hueco anterior para que nadie pueda insertar en el rango.

Ese segundo punto es el precio de este nivel: más bloqueos de rango, más esperas y más *deadlocks* que en `READ COMMITTED`.

Hay un detalle que sorprende a mucha gente: **las lecturas con bloqueo y las escrituras no usan la instantánea**, trabajan sobre la última versión confirmada. Un `SELECT` puede devolverte un saldo de 100 y, acto seguido, un `UPDATE ... SET saldo = saldo - 10` operar sobre un saldo de 50 que otra transacción ya confirmó. Si vas a decidir algo en función de lo que lees, necesitas una lectura con bloqueo; lo explico en [bloqueo optimista y pesimista en MySQL](/blog/bloqueos-optimistas-pesimistas-mysql/).

### SERIALIZABLE

En InnoDB es igual que `REPEATABLE READ`, pero convierte cada `SELECT` normal en un `SELECT ... FOR SHARE` cuando la transacción no está en modo *autocommit*. Así cualquier fila que lees queda bloqueada para escritura hasta el final de la transacción. Es el nivel más estricto y el que peor escala con concurrencia.

## Un ejemplo con dos sesiones

```sql
CREATE TABLE cuentas (
  id    INT PRIMARY KEY,
  saldo DECIMAL(10,2) NOT NULL
);
INSERT INTO cuentas VALUES (1, 100);
```

**Sesión A**:

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
START TRANSACTION;
SELECT saldo FROM cuentas WHERE id = 1;  -- 100
```

**Sesión B** (con *autocommit*):

```sql
UPDATE cuentas SET saldo = 50 WHERE id = 1;
```

**Sesión A**, dentro de la misma transacción:

```sql
SELECT saldo FROM cuentas WHERE id = 1;  -- 50: lectura no repetible
COMMIT;
```

Repite la prueba con `REPEATABLE READ` en la sesión A y el segundo `SELECT` seguirá devolviendo 100.

## Consultar y cambiar el nivel

```sql
-- Nivel de la sesión actual y el global
SELECT @@transaction_isolation, @@global.transaction_isolation;

-- Solo para la siguiente transacción
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Para el resto de la sesión
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Para las conexiones nuevas (no afecta a las ya abiertas)
SET GLOBAL TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

Para que sea permanente, en el fichero de configuración:

```ini
[mysqld]
transaction_isolation = READ-COMMITTED
```

La variable se llama `transaction_isolation` desde MySQL 5.7.20; la antigua `tx_isolation` desapareció en MySQL 8.0.

## ¿Necesito SERIALIZABLE?

Casi nunca. `SERIALIZABLE` cambia rendimiento por consistencia en **todas** las lecturas, cuando normalmente solo unas pocas lo necesitan. Con `REPEATABLE READ` o `READ COMMITTED` puedes conseguir el mismo efecto solo donde hace falta, con lecturas con bloqueo explícitas:

- `SELECT ... FOR SHARE`: otras transacciones pueden leer esas filas, pero no modificarlas ni borrarlas hasta que termines. (`LOCK IN SHARE MODE` es la sintaxis antigua; sigue funcionando por compatibilidad).
- `SELECT ... FOR UPDATE`: bloqueo exclusivo; nadie más puede modificarlas ni bloquearlas hasta que termines.

## Replicación y niveles de aislamiento

El nivel de aislamiento está ligado al formato del *binary log*:

- Con `binlog_format = STATEMENT`, la réplica vuelve a ejecutar las mismas sentencias SQL que el origen, y necesita que produzcan exactamente el mismo resultado. Por eso **InnoDB no permite escribir en `READ COMMITTED` ni en `READ UNCOMMITTED` con formato `STATEMENT`**: la sentencia falla con un error que indica que InnoDB está limitado al registro por filas en esos niveles.
- Con `binlog_format = ROW`, lo que se replica son los cambios en las filas, y cualquier nivel de aislamiento es seguro.

`ROW` es el formato por defecto desde MySQL 5.7.7, y en MySQL 8.0 la variable `binlog_format` está marcada como obsoleta (desde 8.0.34) porque el camino es usar siempre `ROW`. En la práctica, si tu servidor es moderno y no has cambiado ese valor, puedes usar `READ COMMITTED` sin problemas de replicación. Si mantienes un servidor antiguo con `STATEMENT`, revísalo antes de cambiar el nivel.

## Rendimiento: busca el equilibrio

Cuantos más bloqueos, más consistencia y menos concurrencia. Los extremos no compensan: `SERIALIZABLE` penaliza el rendimiento de todo el sistema y `READ UNCOMMITTED` no garantiza que lo que lees sea real. Quedan las dos opciones del medio:

- **`REPEATABLE READ`**: el valor por defecto, una vista estable de los datos durante toda la transacción. Útil para informes o procesos que leen mucho y necesitan coherencia entre consultas.
- **`READ COMMITTED`**: menos bloqueos de rango y menos *deadlocks*. Suele ser la mejor opción para aplicaciones con muchas escrituras concurrentes, siempre que uses formato de *binlog* `ROW` y bloquees explícitamente donde lo necesites.

Sea cual sea el nivel, mantén las transacciones cortas: una transacción larga retiene bloqueos y obliga a InnoDB a conservar versiones antiguas de las filas, y eso afecta a todo el servidor.
