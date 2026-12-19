+++
title = "MySQL y los emojis"
description = "Por qué un emoji acaba como ???? o da el error 1366 en MySQL, y cómo configurar utf8mb4 en tablas, servidor y conexión para que funcione de extremo a extremo."
date = "2020-05-18"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/mysql-emojis.html", "/posts/mysql-emojis/"]
+++

Guardar un emoji en MySQL parece una tontería, y lo es… hasta que un usuario escribe 🚌 en un formulario y en la base de datos aparece `????`, o la aplicación falla con un error que nadie entiende.

La causa casi siempre es la misma: **en algún punto de la cadena no se usa `utf8mb4`**. Para que un emoji llegue intacto, tiene que estar bien configurado en tres sitios:

1. **La columna** (y, por herencia, la tabla y la base de datos).
2. **La conexión** entre tu aplicación y MySQL.
3. **El servidor**, que define los valores por defecto de todo lo anterior.

Basta con que falle uno para que el emoji se pierda. Vamos a ver cómo detectarlo y cómo arreglarlo.

## Por qué `utf8` no sirve

Los emojis están fuera del plano básico de Unicode y en UTF-8 ocupan **4 bytes**. El problema es que el `utf8` histórico de MySQL no es UTF-8 completo: es un alias de **`utf8mb3`**, que solo admite caracteres de hasta 3 bytes. El UTF-8 de verdad en MySQL se llama **`utf8mb4`**.

Desde MySQL 8.0, `utf8mb4` es el juego de caracteres por defecto, con la *collation* `utf8mb4_0900_ai_ci`, y `utf8mb3` está obsoleto. Aun así, el problema sigue apareciendo con frecuencia por tres motivos: tablas creadas en versiones antiguas que se arrastran en cada migración, configuraciones heredadas que fuerzan `utf8` y conexiones que declaran otro juego de caracteres.

## Reproducir el problema

Partimos de una tabla creada como se hacía antes, en `utf8mb3`:

```sql
CREATE TABLE foo (
  id   BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  text VARCHAR(2000) DEFAULT NULL,
  PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;

INSERT INTO foo (text) VALUES ('test case');
INSERT INTO foo (text) VALUES ('🚌');
```

El primer `INSERT` funciona. El segundo depende del `sql_mode`:

- **Con modo estricto** (el valor por defecto desde MySQL 5.7), la sentencia falla:

```text
ERROR 1366 (HY000): Incorrect string value: '\xF0\x9F\x9A\x8C' for column 'text' at row 1
```

- **Sin modo estricto**, MySQL guarda la fila igualmente, sustituye el emoji por `?` y solo deja un *warning*. Este es el caso peligroso, porque la aplicación no se entera:

```text
mysql> INSERT INTO foo (text) VALUES ('🚌');
Query OK, 1 row affected, 1 warning (0.01 sec)

mysql> SHOW WARNINGS;
+---------+------+-----------------------------------------------------------------------+
| Level   | Code | Message                                                               |
+---------+------+-----------------------------------------------------------------------+
| Warning | 1366 | Incorrect string value: '\xF0\x9F\x9A\x8C' for column 'text' at row 1 |
+---------+------+-----------------------------------------------------------------------+
```

Los bytes `F0 9F 9A 8C` son exactamente el emoji 🚌 codificado en UTF-8: 4 bytes que una columna `utf8mb3` no puede guardar. **No ignores los *warnings***: `Query OK` no significa que el dato se haya guardado bien.

## Diagnosticar dónde se rompe

### 1. Mira los bytes, no lo que pinta la consola

Lo que ves en pantalla depende también de tu terminal, así que no te fíes. Compara los bytes guardados con los esperados:

```sql
SELECT id, text, HEX(text) FROM foo;
SELECT HEX('🚌');   -- F09F9A8C si tu conexión usa utf8mb4
```

Si en la tabla ves `3F` (el código de `?`) en lugar de `F09F9A8C`, el emoji se perdió al guardar y no hay forma de recuperarlo.

### 2. Revisa la columna, no solo la tabla

El juego de caracteres de la tabla es solo el valor por defecto para las columnas nuevas; lo que manda es el de cada columna:

```sql
SELECT table_name, column_name, character_set_name, collation_name
FROM information_schema.columns
WHERE table_schema = 'demo'
  AND character_set_name IS NOT NULL
  AND character_set_name <> 'utf8mb4';
```

Esta consulta te lista todas las columnas de texto de la base de datos `demo` que todavía no usan `utf8mb4`.

### 3. Revisa las variables de la sesión y del servidor

```sql
SELECT @@character_set_client,
       @@character_set_connection,
       @@character_set_results,
       @@collation_connection,
       @@character_set_database,
       @@collation_database,
       @@character_set_server,
       @@collation_server,
       @@init_connect\G
```

Prefiero esta consulta a `SHOW VARIABLES LIKE 'character%'` porque en una sola salida tienes juegos de caracteres, *collations* e `init_connect`. En un servidor heredado es habitual encontrar una mezcla como esta:

```text
*************************** 1. row ***************************
    @@character_set_client: utf8mb3
@@character_set_connection: utf8mb3
   @@character_set_results: utf8mb3
     @@collation_connection: utf8mb3_general_ci
  @@character_set_database: latin1
      @@collation_database: latin1_swedish_ci
    @@character_set_server: latin1
        @@collation_server: latin1_swedish_ci
            @@init_connect:
```

Las tres primeras variables describen **tu conexión**: en qué juego de caracteres envía el cliente las consultas y en cuál espera los resultados. Si la conexión es `utf8mb3`, el emoji no llega bien al servidor **aunque la columna sea `utf8mb4`**. Esto es lo que más confunde: la tabla está bien y aun así se pierden los datos.

## La solución

### 1. Convierte las tablas

```sql
ALTER TABLE foo CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

`CONVERT TO` cambia la tabla y **todas sus columnas de texto**. Cambia también el valor por defecto de la base de datos para que las tablas nuevas nazcan bien:

```sql
ALTER DATABASE demo CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

`utf8mb4` es un superconjunto de `utf8mb3`, así que no pierdes datos. Pero antes de lanzarlo en producción revisa esto:

- **Reconstruye la tabla entera** y bloquea las escrituras mientras dura. En tablas grandes, usa `pt-online-schema-change` o `gh-ost`, y pruébalo antes en un entorno parecido a producción.
- **La longitud máxima de los índices.** Cada carácter puede ocupar hasta 4 bytes. Con `ROW_FORMAT=DYNAMIC` (el formato por defecto) el límite de una clave de índice es de 3.072 bytes, es decir, un `VARCHAR(768)`. En tablas antiguas con formato `COMPACT` el límite es de 767 bytes, es decir, `VARCHAR(191)`.
- **Cambia la forma de comparar.** `utf8mb4_0900_ai_ci` no distingue mayúsculas ni acentos (`'José' = 'jose'`) y es `NO PAD`, así que los espacios finales sí cuentan (`'a' <> 'a '`). Un índice `UNIQUE` que antes aceptaba dos valores puede rechazarlos ahora, y al revés.

### 2. Arregla la conexión

En la sesión actual, una sola sentencia ajusta las tres variables de la conexión:

```sql
SET NAMES utf8mb4;
UPDATE foo SET text = '🚌' WHERE id = 2;
```

Pero lo importante es la aplicación: **declara siempre el juego de caracteres en la conexión** y no dependas de lo que tenga configurado el servidor. Por ejemplo, en Python con PyMySQL:

```python
import pymysql

conn = pymysql.connect(
    host="db.example.com",
    user="app",
    password="...",
    database="demo",
    charset="utf8mb4",
)
```

En PHP con PDO, el DSN sería `mysql:host=db.example.com;dbname=demo;charset=utf8mb4`. Cada lenguaje y *framework* tiene su opción: busca la tuya y fíjala explícitamente.

### 3. Fija los valores por defecto del servidor

En MySQL 8.0 ya son los correctos, pero si heredas una configuración antigua, revisa el `my.cnf`:

```ini
[mysqld]
character_set_server = utf8mb4
collation_server     = utf8mb4_0900_ai_ci

[client]
default-character-set = utf8mb4
```

Quita también cualquier `init_connect` o `skip-character-set-client-handshake` que fuerce `utf8`. Ten en cuenta que `init_connect` no se ejecuta para los usuarios con privilegio `CONNECTION_ADMIN` (o `SUPER`), así que no sirve como única solución.

## Conclusión

Con los emojis, MySQL no falla al azar: el carácter se pierde en el primer eslabón que no usa `utf8mb4`. Para que funcione de extremo a extremo:

1. Columnas en `utf8mb4`, comprobadas en `information_schema.columns`.
2. Conexión declarada en `utf8mb4` desde la aplicación.
3. Servidor con `utf8mb4` por defecto.
4. Modo estricto activado, para que un dato mal codificado sea un error y no un `?` silencioso.

Y cuando algo no cuadre, compara los bytes con `HEX()`: es la forma más rápida de saber si el problema está en los datos o solo en cómo se muestran.
