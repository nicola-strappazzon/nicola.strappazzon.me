+++
title = "Buscar registros huérfanos"
description = "Cómo encontrar registros huérfanos en MySQL con NOT EXISTS, por qué NOT IN es peligroso con NULL, cómo corregirlos y cómo evitar que vuelvan a aparecer."
date = "2016-02-12"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/registros-huerfanos.html", "/posts/buscar-registros-huerfanos/"]
+++

Un **registro huérfano** es una fila hija cuya clave foránea apunta a un padre que **no existe**. Por ejemplo, un pago que referencia un alquiler que ya se borró.

Aparecen cuando la relación no está protegida por una clave foránea, o cuando alguien la desactivó temporalmente con [`foreign_key_checks`][1] para cargar o borrar datos. Si tu esquema tiene alguno de estos dos casos, conviene buscarlos de vez en cuando, porque falsean informes, rompen *joins* y pueden hacer fallar la creación de la clave foránea más adelante.

En los ejemplos uso la base de datos de prueba [Sakila][2]: la tabla hija es `payment` y la padre, `rental`.

## Cuidado con los NULL

Una clave foránea a `NULL` **no es un huérfano**: significa que esa fila no tiene padre, y en una relación opcional es perfectamente válido. En Sakila, `payment.rental_id` admite `NULL` a propósito. Antes de tratar los `NULL` como un error, comprueba si la relación es obligatoria (la columna debería ser `NOT NULL`) u opcional.

Lo que buscamos, por tanto, son las filas con un valor **no nulo** que no existe en la tabla padre.

## Cómo encontrarlos

La forma que recomiendo es `NOT EXISTS`: expresa exactamente lo que buscas y no tiene sorpresas con los `NULL`.

```sql
SELECT COUNT(*)
FROM payment AS child
WHERE child.rental_id IS NOT NULL
  AND NOT EXISTS (
    SELECT 1
    FROM rental AS parent
    WHERE parent.rental_id = child.rental_id
  );
```

Con un `LEFT JOIN` también funciona y es igual de correcto:

```sql
SELECT COUNT(*)
FROM payment AS child
LEFT JOIN rental AS parent ON parent.rental_id = child.rental_id
WHERE child.rental_id IS NOT NULL
  AND parent.rental_id IS NULL;
```

### El problema de `NOT IN`

La que se suele escribir primero es esta:

```sql
SELECT COUNT(*)
FROM payment
WHERE rental_id NOT IN (SELECT rental_id FROM rental);
```

Aquí da el resultado correcto, pero por casualidad, y tiene dos trampas relacionadas con los `NULL`:

1. **Si la fila hija tiene `NULL`**, `NULL NOT IN (...)` no es verdadero sino *desconocido*, así que la fila se descarta sin que lo hayas pedido. En este caso coincide con lo que queremos, pero no es evidente al leer la consulta.
2. **Si la subconsulta devuelve algún `NULL`**, `NOT IN` no devuelve **ninguna fila**, porque cualquier valor comparado con `NULL` da *desconocido*. Aquí no pasa porque `rental.rental_id` es la clave primaria, pero si comparas contra una columna que admite `NULL`, la consulta te dirá que no hay huérfanos aunque los haya.

Por eso prefiero `NOT EXISTS`: el resultado no depende de que las columnas admitan o no `NULL`.

### ¿Y el rendimiento?

En versiones antiguas de MySQL había diferencias importantes entre las tres formas. Desde **MySQL 8.0.17**, el optimizador convierte `NOT EXISTS` y `NOT IN` en un *antijoin*, igual que el `LEFT JOIN ... IS NULL`, y normalmente las tres acaban con un plan muy parecido. Lo importante es que la columna de la tabla padre esté indexada (si es su clave primaria, ya lo está). Si tienes dudas, compáralas con `EXPLAIN`.

## Qué hacer con ellos

Antes de tocar nada, **guarda una copia** de las filas afectadas para poder revisarlas o restaurarlas:

```sql
CREATE TABLE payment_huerfanos AS
SELECT child.*
FROM payment AS child
WHERE child.rental_id IS NOT NULL
  AND NOT EXISTS (
    SELECT 1 FROM rental AS parent WHERE parent.rental_id = child.rental_id
  );
```

Después, según el modelo, tienes tres opciones:

- **Poner la clave foránea a `NULL`**, si la relación es opcional. Es justo lo que hace Sakila al borrar un alquiler (`ON DELETE SET NULL`), así que aquí es la opción coherente.
- **Asignarlos a un registro padre provisional**, creado para agruparlos, si la relación es obligatoria y los datos tienen valor. Es mi opción preferida cuando el modelo lo permite: conservar los datos es la prioridad, y siempre se pueden revisar más tarde.
- **Borrarlos**, solo si estás seguro de que no aportan nada y ya tienes la copia.

Por ejemplo, la primera opción:

```sql
UPDATE payment AS child
SET child.rental_id = NULL
WHERE child.rental_id IS NOT NULL
  AND NOT EXISTS (
    SELECT 1 FROM rental AS parent WHERE parent.rental_id = child.rental_id
  );
```

Hazlo dentro de una transacción y vuelve a lanzar la consulta de búsqueda para verificar que el resultado es cero antes de confirmar con `COMMIT`.

## Evita que vuelvan a aparecer

Buscar huérfanos es apagar fuegos. La solución definitiva es que la base de datos no los permita:

- Si la relación no tiene clave foránea, **créala** cuando los datos estén limpios.
- Si alguien usa `SET foreign_key_checks = 0`, que sea solo en procesos controlados. Ten en cuenta que, al volver a activarlo, **MySQL no revisa los datos que entraron mientras estaba desactivado**. Lo mismo ocurre si creas una clave foránea con `foreign_key_checks = 0`: no se validan las filas existentes. Después de cualquiera de las dos cosas, lanza la búsqueda de huérfanos.

[1]: https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_foreign_key_checks
[2]: https://dev.mysql.com/doc/sakila/en/
