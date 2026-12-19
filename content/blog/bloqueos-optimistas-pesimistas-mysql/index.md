+++
title = "Bloqueo optimista y pesimista en MySQL"
description = "Diferencias entre bloqueo pesimista (FOR UPDATE) y optimista (columna de versión) en MySQL, con ejemplos, y por qué el optimista encaja mejor en la mayoría de aplicaciones web."
date = "2015-11-17"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/bloqueos-optimistas-pesimistas-mysql.html", "/posts/bloqueos-optimistas-pesimistas-mysql/"]
+++

Cuando dos procesos quieren modificar el mismo dato a la vez, alguien tiene que decidir quién gana. Hay dos formas de hacerlo: **bloquear antes** (pesimista) o **comprobar al escribir** (optimista). Mi recomendación para la mayoría de aplicaciones web es la segunda, y en este artículo explico por qué.

## Bloqueos y niveles de aislamiento no son lo mismo

Conviene separar dos conceptos que se suelen mezclar:

- Los **bloqueos** son la herramienta que usa InnoDB para que dos transacciones no modifiquen la misma fila a la vez. Un `UPDATE` o un `DELETE` bloquean siempre las filas que tocan, y además puedes pedir un bloqueo explícito al leer con `SELECT ... FOR UPDATE` o `SELECT ... FOR SHARE`.
- El [nivel de aislamiento](/blog/niveles-aislamiento/) define **qué ve** una transacción de los cambios de las demás, y también influye en cuántos bloqueos de rango usa InnoDB.

Los bloqueos existen para garantizar las propiedades [ACID](https://es.wikipedia.org/wiki/ACID). Bien usados permiten **concurrencia**; mal usados provocan **contención**: procesos haciendo cola para acceder al mismo recurso, y eso en producción se nota enseguida.

## Bloqueo pesimista

Parte de la idea de que habrá conflicto, así que **se apodera del recurso antes de modificarlo** y no lo suelta hasta el final de la transacción. En MySQL se hace con:

- [`SELECT ... FOR UPDATE`](https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html): bloqueo exclusivo de las filas leídas.
- `SELECT ... FOR SHARE` (antes `LOCK IN SHARE MODE`): bloqueo compartido; otros pueden leer, pero no modificar.
- [`LOCK TABLES`](https://dev.mysql.com/doc/refman/8.0/en/lock-tables.html): bloquea tablas enteras. Con InnoDB casi nunca hace falta y conviene evitarlo.

```sql
START TRANSACTION;
SELECT stock FROM productos WHERE id = 42 FOR UPDATE;
-- la aplicación comprueba que hay stock suficiente
UPDATE productos SET stock = stock - 1 WHERE id = 42;
COMMIT;
```

Mientras esta transacción esté abierta, cualquier otra que intente bloquear o modificar el producto 42 se queda esperando. Los problemas aparecen cuando:

- **La transacción dura demasiado**: si entre el `SELECT` y el `COMMIT` hay una llamada a un servicio externo o lógica lenta, todos los demás esperan. Si la espera supera `innodb_lock_wait_timeout` (50 segundos por defecto), reciben un error.
- **Dos transacciones bloquean recursos en distinto orden**: la A bloquea el producto 1 y pide el 2; la B bloquea el 2 y pide el 1. Es un [*deadlock*](https://es.wikipedia.org/wiki/Bloqueo_mutuo): InnoDB lo detecta y deshace una de las dos, que la aplicación debe reintentar.
- **Se pierde la conexión con la transacción abierta**: el bloqueo se mantiene hasta que el servidor detecta la desconexión y hace *rollback*.

Bien acotado tiene su sitio (lo cuento con un caso práctico en [ejemplo de bloqueo pesimista en MySQL](/blog/mysql-bloqueo-pesimista/)), pero es fácil que acabe generando contención.

## Bloqueo optimista

Parte de la idea contraria: los conflictos son raros, así que **no bloquea nada al leer** y comprueba en el momento de escribir que nadie ha modificado el dato mientras tanto. No hay una instrucción SQL específica: se implementa con una columna de versión y un `UPDATE` condicional. La idea recuerda al [MVCC](https://en.wikipedia.org/wiki/Multiversion_concurrency_control) que usa InnoDB internamente, pero aquí las versiones las gestiona la aplicación.

```sql
ALTER TABLE productos ADD COLUMN version INT UNSIGNED NOT NULL DEFAULT 0;
```

El flujo es:

```sql
-- 1. Leer el dato y su versión, sin bloquear
SELECT stock, version FROM productos WHERE id = 42;
-- stock = 10, version = 7

-- 2. Escribir solo si la versión sigue siendo la que leímos
UPDATE productos
   SET stock = 9, version = version + 1
 WHERE id = 42 AND version = 7;
```

Si el `UPDATE` afecta a **1 fila**, nadie se ha adelantado y el cambio es válido. Si afecta a **0 filas**, otra sesión modificó el producto entre la lectura y la escritura: la aplicación vuelve a leer y decide si reintenta o avisa al usuario. El número de filas afectadas lo devuelve el driver, o `ROW_COUNT()` en SQL.

Entre la lectura y la escritura no hay ningún bloqueo retenido, y el `UPDATE` solo bloquea la fila durante el instante que tarda en ejecutarse. Por eso apenas hay contención y los *deadlocks* son muy poco probables. Además funciona aunque la lectura y la escritura estén en peticiones HTTP distintas, algo imposible con un bloqueo pesimista.

## ¿Cuál uso?

Para la mayoría de aplicaciones web, **el bloqueo optimista**: una columna de versión y un `UPDATE` con la versión en el `WHERE`. Los ORM lo traen implementado: en Hibernate/JPA basta con anotar la columna con `@Version`, y en Rails (ActiveRecord) con añadir una columna `lock_version`. Solo tienes que añadir la columna y gestionar la excepción de conflicto.

El pesimista lo reservo para cuando los conflictos son frecuentes y reintentar sale caro, o cuando necesito garantizar un orden estricto, como una numeración correlativa. En ese caso, transacciones lo más cortas posible y siempre bloqueando los recursos en el mismo orden.
