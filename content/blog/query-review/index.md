+++
featured = true
weight = 3
title = "Query review: cómo revisar los cambios de base de datos en una Pull Request"
description = "Checklist para revisar cambios de esquema y consultas de MySQL en una Pull Request: nombres, tipos, claves, índices, migraciones sin bloqueos y un ejemplo."
date = "2020-06-27"
lastmod = "2026-12-17"
tags = ["database"]
aliases = ["/query-review.html", "/posts/query-review/"]
+++

El código de *backend* y de *frontend* pasa por revisión antes de llegar a producción. Los cambios en la base de datos deberían pasar por lo mismo, y con más motivo: un error en el código se arregla con otro despliegue, pero un mal modelo de datos o una migración que bloquea una tabla grande se pagan durante años o tiran el servicio.

A esa revisión de los cambios de base de datos en una *Pull Request* la llamo **query review**. El objetivo es enterarse de lo que cambia, validarlo, mantener un estándar común y evitar problemas futuros.

## Empieza por el requisito, no por el modelo

Lo más difícil de revisar un modelo de datos es que normalmente llega ya resuelto: te presentan las tablas y te las venden junto con la idea. Así es fácil revisar los detalles y no cuestionar el diseño.

Pide primero **el requisito**, explicado sin tablas: qué datos hay que guardar, cómo se van a consultar, con qué volumen y con qué frecuencia. Con eso puedes juzgar si el modelo propuesto es el adecuado, y no solo si está bien escrito.

## Quién aplica el cambio

En tablas muy grandes o con mucho tráfico, puede que la migración no la deba ejecutar el *pipeline* de despliegue, sino la persona responsable de la base de datos, con la herramienta adecuada y en el momento adecuado, para no degradar ni tirar el servicio. En ese caso, después hay que marcar la migración como aplicada en la tabla de migraciones del *framework*, según la herramienta que uséis.

## Checklist

### Nombres

- **Nombres en inglés y en *snake_case***: `order_items`, no `OrderItems` ni `order.items`. Nada de puntos, espacios ni otros símbolos.
- **Tablas en plural** (contienen muchos registros) y **columnas en singular** (describen un registro).
- **Tablas intermedias** con el nombre de las dos tablas que relacionan: `users` y `products` dan `users_products`.
- **No uses palabras reservadas** como `order`, `group`, `key` o `rank` (reservada desde MySQL 8.0). Obligan a usar comillas invertidas en cada consulta y un día alguien las olvida. Puedes comprobarlo en la propia base de datos:

```sql
SELECT word FROM information_schema.keywords
WHERE reserved = 1 AND word IN ('ORDER', 'STATUS', 'USER', 'RANK');
```

- **Nombres cortos**: el límite para tablas, columnas, índices y restricciones es de 64 caracteres, y los nombres largos se hacen incómodos mucho antes.

### Tablas

- **Motor InnoDB** siempre.
- **`utf8mb4`** como juego de caracteres, con la *collation* por defecto de MySQL 8.0, `utf8mb4_0900_ai_ci`, salvo que el tipo de búsqueda necesite otra. Nunca `utf8`, que en MySQL es `utf8mb3` y no admite emojis.
- **Clave primaria en todas las tablas.** En MySQL 8.0.13 o superior puedes obligar a ello con `sql_require_primary_key = ON`. Una tabla sin clave primaria es un problema para la replicación y para herramientas como `pt-online-schema-change`.
- **`ROW_FORMAT`**: no hace falta indicarlo. `DYNAMIC` es el valor por defecto desde MySQL 5.7 y es el adecuado para uso general.
- **Columnas de auditoría**: `created_at`, `updated_at` y, si hay borrado lógico, `deleted_at`. Si necesitas saber quién hizo el cambio, `created_by` y `deleted_by` con el `BIGINT UNSIGNED` del usuario de la aplicación.
- **Documenta** la tabla con un `COMMENT` breve.

### Claves primarias e identificadores

- **`BIGINT UNSIGNED NOT NULL AUTO_INCREMENT`** como clave primaria. Es compacta, ordenada y hace que las inserciones en InnoDB sean eficientes.
- **Evita las claves primarias compuestas**. Si necesitas que una combinación sea única, por ejemplo en una tabla intermedia, añade un índice `UNIQUE` sobre esas columnas.
- **Si necesitas un identificador público** (en URLs o APIs, para no exponer el `id` secuencial), añade una columna UUID con un índice `UNIQUE`, generada por la aplicación o por MySQL. Guárdala como **`BINARY(16)`** con `UUID_TO_BIN()` y `BIN_TO_UUID()` (MySQL 8.0): ocupa 16 bytes en lugar de 36 y los índices son más pequeños y rápidos. Si la legibilidad pesa más, usa `CHAR(36)` con `CHARACTER SET ascii`, nunca en `utf8mb4`.

### Claves foráneas

- **Nombre**: la tabla referenciada en singular más el sufijo `_id`: `user_id`, `profile_id`, `address_id`.
- **Mismo tipo exacto** en las dos columnas de la relación, incluido `UNSIGNED`: si la clave primaria es `BIGINT UNSIGNED`, la clave foránea también.
- **El sufijo `_id` es solo para claves foráneas.** Para identificadores que vienen de fuera del modelo usa el nombre de la funcionalidad y un sufijo descriptivo: `auth_token`, `publication_code`.
- **Que admita `NULL` solo si la relación es opcional de verdad.** Una clave foránea que admite `NULL` "por si acaso" suele esconder registros huérfanos o un modelo poco claro.
- **Evita las acciones en cascada** (`ON DELETE CASCADE`). Usa `RESTRICT`, que es el comportamiento por defecto. Un borrado en cascada no deja rastro, es difícil o imposible de recuperar, puede convertirse en una operación enorme que bloquea muchas filas y, además, no dispara los *triggers* de las tablas hijas.

### Columnas y tipos de datos

- **Elige el tipo con criterio**: `CHAR`, `VARCHAR`, `TEXT` o `ENUM` tienen implicaciones distintas en almacenamiento, memoria e índices. Usa el tipo más pequeño que cubra el caso real.
- **No uses `''` como sustituto de `NULL`.** Si un valor puede no existir, que sea `NULL`; si siempre existe, `NOT NULL` y, si tiene sentido, un valor por defecto con significado.
- **Fechas**: `TIMESTAMP` solo llega hasta el 19 de enero de 2038. Para fechas que puedan ir más allá (vencimientos, contratos), usa `DATETIME`.
- **Documenta** cada columna con un `COMMENT` breve y significativo.

### Índices

- **Nombres con sufijo**: `_idx` para índices normales y `_uq` para únicos.
- **Todo índice nuevo debe venir con la consulta que lo justifica** y su `EXPLAIN`. Un índice sin consulta es coste de escritura y de disco sin beneficio.
- **No dupliques índices.** InnoDB necesita un índice en cada clave foránea y lo crea automáticamente si no existe. No añadas otro igual, ni uno sobre una columna que ya es la primera de otro índice, de la clave primaria o de un `UNIQUE`. Para encontrar los que sobran tienes `sys.schema_redundant_indexes` y `sys.schema_unused_indexes`.
- **Usa `UNIQUE`** cuando el negocio lo exija, por ejemplo en `users.email`. Es la única forma fiable de evitar duplicados: la validación en la aplicación no resiste dos peticiones simultáneas.

### Consultas

- **Revisa el `EXPLAIN`** de las consultas nuevas o modificadas. Las señales de alarma son un recorrido completo de una tabla grande (`type: ALL`), `Using temporary` y `Using filesort` sobre muchas filas.
- **`JOIN`, `GROUP BY` y `ORDER BY` sobre muchos datos deben apoyarse en índices.** Los `JOIN`, además, deben hacerse entre columnas del mismo tipo y *collation*, o el índice no se usará.
- **Evita listas enormes en `IN`** (cientos o miles de valores generados por la aplicación). Suele ser mejor procesar por lotes o cruzar con una tabla.

### Migraciones sin bloqueos

- **Comprueba qué bloquea el cambio** antes de lanzarlo. MySQL 8.0 resuelve muchas operaciones con `ALGORITHM=INSTANT` (por ejemplo, añadir una columna) o `INPLACE`, pero otras reconstruyen la tabla entera y bloquean las escrituras mientras duran.
- **Si el bloqueo supera lo que tu aplicación tolera**, usa `pt-online-schema-change` o `gh-ost`. El umbral lo marcan los *timeouts* de tu aplicación: si tu servidor web corta las peticiones a los 10 segundos, un bloqueo de 10 segundos ya es una caída.
- **Cuidado con el *metadata lock*.** Incluso un cambio instantáneo tiene que esperar a que terminen las transacciones abiertas sobre la tabla, y mientras espera bloquea todas las consultas nuevas. Limita esa espera en la sesión de la migración:

```sql
SET SESSION lock_wait_timeout = 5;
ALTER TABLE vouchers ADD COLUMN notes VARCHAR(255) NULL, ALGORITHM=INSTANT;
```

- **Piensa en las réplicas**: un cambio largo en el origen se aplica después en cada réplica y genera retraso de replicación. Ten claro cuál es el retraso máximo aceptable.
- **Prueba la migración** en un entorno lo más parecido posible a producción, con un volumen de datos real.

### Excepciones

Siempre habrá excepciones por reglas de negocio. Está bien, siempre que se **documenten**, para que nadie tenga que adivinar dentro de un año por qué esa tabla es distinta.

## Ejemplo

Una tabla mínima que cumple la checklist:

```sql
CREATE TABLE vouchers (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  uuid       BINARY(16)      NOT NULL COMMENT 'Identificador público',
  user_id    BIGINT UNSIGNED NOT NULL COMMENT 'Usuario propietario del vale',
  created_at TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP       NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP       NULL DEFAULT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY vouchers_uuid_uq (uuid),
  KEY vouchers_user_id_idx (user_id),
  CONSTRAINT vouchers_user_id_fk FOREIGN KEY (user_id) REFERENCES users (id)
    ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
  COMMENT='Vales de descuento de los usuarios';
```

Y así se usa el UUID:

```sql
INSERT INTO vouchers (uuid, user_id) VALUES (UUID_TO_BIN(UUID(), 1), 42);

SELECT BIN_TO_UUID(uuid, 1) AS uuid, user_id, created_at
FROM vouchers
WHERE uuid = UUID_TO_BIN('...', 1);
```

El segundo argumento (`1`) reordena las partes del UUID para que los valores generados por `UUID()` sean crecientes y se inserten de forma ordenada en el índice. Si usas esa opción, úsala siempre, al guardar y al leer.

Fíjate también en lo que **no** tiene: no hay índices sobre `created_at`, `updated_at` o `deleted_at` "por si acaso". Se añadirán cuando haya una consulta que los necesite, con su `EXPLAIN`.

## Conclusión

Una query review no consiste en aplicar reglas a ciegas, sino en hacer siempre las mismas preguntas: ¿qué problema resuelve este modelo?, ¿qué consultas lo van a usar?, ¿cómo se va a aplicar en producción sin bloquear nada? Si la *Pull Request* responde a esas tres preguntas, la mitad de la revisión ya está hecha.
