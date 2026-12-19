+++
featured = true
weight = 6
title = "Actualizar una tabla grande en MySQL por lotes, sin bloquearla"
description = "Dos formas de actualizar muchas filas en MySQL sin bloquear la aplicación: sentencias por lotes desde un fichero con awk y un procedimiento almacenado con LIMIT."
date = "2016-04-11"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/actualizar-bloquearla.html", "/posts/actualizar-sin-bloquear/"]
+++

De vez en cuando toca actualizar muchas filas de una tabla grande en producción. Hacerlo con un único `UPDATE` es tentador, pero es mala idea: aunque InnoDB bloquea por filas y no la tabla entera, un `UPDATE` masivo bloquea **todas las filas que recorre** hasta que termina, genera una transacción enorme que es costosa de deshacer si algo falla, y en la réplica se aplica de golpe y provoca retraso. Para la aplicación, el efecto es muy parecido a tener la tabla bloqueada.

La alternativa es **actualizar por lotes pequeños**, cada uno en su propia transacción, con una pausa entre lote y lote para que las transacciones de la aplicación puedan pasar. Aquí van dos formas rápidas de hacerlo sin escribir un script completo.

## Desde un fichero, con awk

Tengo un CSV con pares `email,token` y quiero asignar cada token a su usuario. En lugar de escribir un script, genero las sentencias con `awk` y se las paso directamente al cliente de MySQL:

```bash
awk -F ',' -v q="'" '{
  printf "UPDATE users SET token = %s%s%s WHERE token IS NULL AND email = %s%s%s;\n", q, $2, q, q, $1, q
  system("sleep 0.1")
}' tokens.csv \
| mysql --login-path=foo \
        --safe-updates \
        --batch \
        --silent \
        --database=foo
```

Qué hace cada parte:

- `awk` lee el fichero y, por cada línea, genera un `UPDATE` de una sola fila. Con *autocommit*, cada sentencia es su propia transacción.
- `system("sleep 0.1")` hace una pausa de 100 milisegundos entre sentencias para no saturar el servidor.
- `--login-path` lee las credenciales de `mysql_config_editor`, así no aparecen en la línea de comandos.
- `--safe-updates` rechaza cualquier `UPDATE` o `DELETE` sin una condición sobre una clave o un `LIMIT`, una buena red de seguridad. Para que no rechace estas sentencias, `email` debe tener índice (y lo necesita igualmente para que cada `UPDATE` sea instantáneo).

Dos advertencias. El cliente `mysql` se detiene en el primer error, salvo que añadas `--force`. Y este método **no escapa los valores**: si el fichero puede contener comillas o viene de una fuente que no controlas, no lo uses. En ese caso es mejor cargar el fichero en una tabla temporal con `LOAD DATA` y actualizar con un `UPDATE ... JOIN` por lotes.

## Con un procedimiento almacenado

Cuando los datos ya están en la base de datos, un procedimiento almacenado hace el trabajo sin salir del servidor. Por ejemplo, para marcar los nombres de usuario de las cuentas borradas:

```sql
DROP PROCEDURE IF EXISTS sp_users_update;

DELIMITER //
CREATE PROCEDURE sp_users_update()
BEGIN
  DECLARE affected INT DEFAULT 1;

  WHILE affected > 0 DO
    UPDATE users
       SET username = CONCAT('DELETED_', username)
     WHERE deleted_at IS NOT NULL
       AND username NOT LIKE 'DELETED\_%'
     ORDER BY id
     LIMIT 1000;

    SET affected = ROW_COUNT();

    DO SLEEP(2);
  END WHILE;
END //
DELIMITER ;

CALL sp_users_update();

DROP PROCEDURE IF EXISTS sp_users_update;
```

Cada vuelta actualiza como máximo 1.000 filas, guarda cuántas ha modificado con `ROW_COUNT()` y espera dos segundos. Cuando un lote no modifica ninguna fila, termina. Algunos detalles importantes:

- **La condición del `WHERE` debe excluir las filas ya actualizadas**, si no, el bucle no termina nunca. Aquí lo hace `NOT LIKE 'DELETED\_%'`.
- En `LIKE`, el guion bajo es un comodín que significa "cualquier carácter". Por eso lo escapo con `\_`: sin el escape, `'DELETED_%'` también coincidiría con `DELETEDX…`.
- Con *autocommit* activo, cada `UPDATE` se confirma por separado, que es justo lo que queremos. No lo envuelvas en una transacción.
- `ORDER BY id` hace que cada lote sea determinista.
- Si `deleted_at` no tiene índice, cada lote recorre la tabla desde el principio. Con tablas muy grandes, es mejor recorrer por rangos de clave primaria (`WHERE id BETWEEN @desde AND @hasta`) para que cada lote lea solo lo que necesita.

Con tablas grandes notarás un aumento de CPU mientras dura el proceso, sobre todo si el filtro no usa índices. Por eso conviene probarlo antes en un entorno de pruebas y ajustar el tamaño del lote y la pausa vigilando la carga del servidor y el retraso de las réplicas.

## Conclusión

Un cambio masivo no tiene por qué ser una ventana de mantenimiento. Lotes pequeños, transacciones cortas y una pausa entre ellos permiten actualizar millones de filas con la aplicación funcionando. Para mí, tanto el `awk` como el procedimiento son alternativas más rápidas de preparar que un script, y suficientes para la mayoría de los casos puntuales.
