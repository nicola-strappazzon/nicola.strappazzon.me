+++
title = "Tablas genéricas de tipos y atributos (LOV y EAV): cuándo usarlas y cuándo no"
description = "Las tablas genéricas de tipos y atributos (LOV y EAV) parecen flexibles, pero tienen costes. Cuándo usarlas y qué alternativas ofrece MySQL 8."
date = "2010-10-30"
lastmod = "2026-12-17"
tags = ["database", "model"]
aliases = ["/eav-lof.html", "/posts/eav-lof/"]
+++

Hay un problema que aparece en casi todos los modelos de datos: columnas con **valores codificados que nadie sabe interpretar**. Un booleano para el género, una `M` y una `F`, un `VEN` y un `EXT`… Una solución muy popular es crear una única tabla genérica de **tipos y atributos** (a veces llamada *List of Values*, LOV) que guarde todas esas listas.

Es una idea tentadora porque parece flexible y ordenada, pero tiene costes importantes, y a menudo se confunde con otro patrón, **EAV** (*Entity-Attribute-Value*), que tiene problemas todavía mayores. En este artículo explico el problema que intentan resolver, cómo se implementan, por qué en la mayoría de casos hay opciones mejores y cuándo sí tiene sentido usarlos.

## El problema: valores que no se explican solos

Dos casos muy habituales:

- **Booleanos con significado inventado.** Una columna `genero` de tipo booleano donde `true` significa "femenino"… o "masculino", según quién la diseñó. La única forma de saberlo es preguntar o explorar los datos.
- **Códigos sin validar.** `M` y `F` para el género, `VEN` y `EXT` para la nacionalidad. Si nada impide guardar una `X` o un `ven` en minúsculas, tarde o temprano aparecen, y cada informe acaba con su propio `CASE` para traducir los códigos.

Ojo: el problema no es usar un código corto, sino que **el código no esté documentado ni validado por la base de datos**.

## La tabla genérica de tipos y atributos (LOV)

La idea es guardar todas las listas de valores del sistema en dos tablas: `tipos`, con cada lista (género, estado civil, nacionalidad…), y `atributos`, con los valores posibles de cada una.

![Modelo con la tabla tipos relacionada con la tabla atributos](EAV01.png)

Con algunos datos:

![Contenido de las tablas tipos y atributos: género, estado civil y nacionalidad con sus valores](EAV02.png)

Así, en lugar de crear una tabla por cada lista, todas las columnas codificadas de otras tablas apuntan a `atributos`:

![Tabla usuarios con varias claves foráneas hacia la tabla atributos](EAV04.png)

### Su punto débil: la clave foránea no protege lo que crees

Fíjate en esta tabla `usuarios`. Las celdas marcadas en rojo tienen valores que existen en `atributos`, pero que **no corresponden al tipo de la columna**: en `fk_nacionalidad` hay un 1 (Femenino) y un 6 (Concubinato).

![Tabla usuarios con valores de atributos que no corresponden a la columna](EAV03.png)

La clave foránea solo comprueba que el valor existe en `atributos`, no que pertenezca a la lista correcta. Es decir, **se pierde parte de la integridad que se pretendía ganar**. Para evitarlo se suelen añadir triggers, pero hay una solución declarativa: incluir el tipo en la clave foránea.

```sql
CREATE TABLE atributos (
  id      INT UNSIGNED NOT NULL PRIMARY KEY,
  tipo_id INT UNSIGNED NOT NULL,
  nombre  VARCHAR(50)  NOT NULL,
  UNIQUE KEY uk_atributos_tipo_id (tipo_id, id),
  CONSTRAINT fk_atributos_tipos FOREIGN KEY (tipo_id) REFERENCES tipos (id)
);

CREATE TABLE usuarios (
  id               INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nombre           VARCHAR(100) NOT NULL,
  genero_tipo      INT UNSIGNED NOT NULL DEFAULT 1,
  genero_id        INT UNSIGNED NOT NULL,
  CONSTRAINT chk_usuarios_genero_tipo CHECK (genero_tipo = 1),
  CONSTRAINT fk_usuarios_genero
    FOREIGN KEY (genero_tipo, genero_id) REFERENCES atributos (tipo_id, id)
);
```

Funciona, pero fíjate en el precio: una columna extra y una restricción extra **por cada lista**. Y el resto de problemas sigue ahí:

- **Todas las listas comparten estructura.** Si una necesita un campo propio (el código ISO de un país, el orden de un estado), o lo añades a todas o empiezas a usar columnas genéricas como `valor`.
- **Una tabla para todo** acaba siendo un punto de contención y de confusión: cualquier cambio en ella afecta a todo el modelo.
- **El modelo se lee peor.** Un diagrama donde diez columnas apuntan a `atributos` dice mucho menos que uno donde cada una apunta a `paises` o `estados_civiles`.

## Mejores alternativas

### Una tabla de catálogo por lista

Es la opción más simple y la que recomiendo por defecto. Una tabla pequeña por cada lista, con su clave foránea:

```sql
CREATE TABLE estados_civiles (
  id     TINYINT UNSIGNED NOT NULL PRIMARY KEY,
  nombre VARCHAR(30)      NOT NULL UNIQUE
);

ALTER TABLE usuarios
  ADD COLUMN estado_civil_id TINYINT UNSIGNED NULL,
  ADD CONSTRAINT fk_usuarios_estados_civiles
    FOREIGN KEY (estado_civil_id) REFERENCES estados_civiles (id);
```

Tener muchas tablas pequeñas no es un problema: ocupan poco, se cachean enseguida y cada una documenta exactamente lo que contiene. Además, cada lista puede tener sus propias columnas.

### `ENUM` o `CHECK` para listas cortas y estables

Si la lista es corta y casi nunca cambia, no hace falta ni tabla:

```sql
ALTER TABLE usuarios
  ADD COLUMN estado ENUM('activo', 'bloqueado', 'baja') NOT NULL DEFAULT 'activo';

-- o, con un código corto validado (MySQL 8.0.16 o superior):
ALTER TABLE usuarios
  ADD COLUMN nacionalidad CHAR(3) NOT NULL DEFAULT 'VEN',
  ADD CONSTRAINT chk_usuarios_nacionalidad CHECK (nacionalidad IN ('VEN', 'EXT'));
```

El valor se explica solo y el motor rechaza cualquier otro. A cambio, añadir un valor nuevo requiere un `ALTER TABLE`, así que no lo uses para listas que cambian a menudo.

## EAV: un patrón distinto, con más riesgos

El EAV propiamente dicho no guarda listas de valores, sino **los propios datos**: en lugar de una columna por atributo, cada atributo de cada entidad es una fila.

| entidad_id | atributo | valor |
|-----------:|----------|-------|
| 1          | color    | rojo  |
| 1          | talla    | M     |
| 1          | peso     | 0.35  |

Da una flexibilidad total (puedes añadir atributos sin tocar el esquema), pero la pagas cara:

- **Sin tipos de datos**: todo es texto, así que nada impide guardar `"abc"` como peso.
- **Sin `NOT NULL`, `UNIQUE` ni claves foráneas** por atributo: el motor no puede proteger los datos.
- **Consultas complejas y lentas**: reconstruir una fila con cinco atributos son cinco *joins* o un pivote con `GROUP BY`, y los índices ayudan poco.

Por eso EAV se considera un antipatrón en la mayoría de casos. Tiene sentido cuando los atributos son realmente impredecibles y muy dispersos (catálogos con miles de características distintas por categoría, datos clínicos, configuraciones definidas por el usuario), y aun así hoy hay una alternativa mejor.

### La alternativa moderna: columnas JSON

Desde MySQL 5.7, y mucho mejor en 8.0, puedes guardar los atributos variables en una columna `JSON` (que el motor valida) y crear **columnas generadas con índice** para los que se consultan a menudo:

```sql
CREATE TABLE productos (
  id        INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  nombre    VARCHAR(200) NOT NULL,
  atributos JSON,
  color     VARCHAR(30) AS (atributos->>'$.color') VIRTUAL,
  INDEX idx_productos_color (color)
);

SELECT id, nombre
FROM productos
WHERE color = 'rojo';
```

Lo fijo y lo importante va en columnas normales, con sus tipos y restricciones; lo variable va en el JSON, y lo que se busca a menudo se indexa con una columna generada. Si un atributo es una lista (por ejemplo, etiquetas), MySQL 8.0.17 o superior permite un índice *multi-valued* sobre el array.

## Conclusión

- El problema de fondo es real: **los valores codificados deben ser legibles y estar validados por la base de datos**.
- Una tabla genérica de tipos y atributos lo resuelve a medias y complica el modelo. Por defecto, usa **una tabla de catálogo por lista**, o `ENUM`/`CHECK` si la lista es corta y estable.
- **EAV** es para casos muy concretos. Antes de usarlo, prueba con columnas normales para lo fijo y **JSON con columnas generadas** para lo variable.
