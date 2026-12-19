+++
featured = true
weight = 4
title = "Errores frecuentes en la normalización y el diseño de una base de datos"
description = "Los errores de diseño que más veo en bases de datos relacionales: mala normalización, sin claves foráneas ni restricciones, sin convenciones ni documentación."
date = "2010-08-05"
lastmod = "2026-12-17"
tags = ["database"]
aliases = ["/errores-frecuentes-normalizacion.html", "/posts/errores-frecuentes-normalizacion/"]
+++

He revisado muchas bases de datos de empresas de todo tipo y tamaño, y casi todas comparten el mismo síntoma: **la aplicación funciona, pero mal**. Lenta, con datos que no cuadran y con cambios que cuestan más de lo que deberían.

La causa casi nunca es el motor. Es el **diseño**: un modelo que no aprovecha lo que el gestor de bases de datos ya sabe hacer. La base de datos es el núcleo del sistema; si el modelo es correcto, íntegro y coherente, todo lo que se construye encima es más sencillo de programar, de mantener y de operar.

Estos son los errores que más me encuentro.

## 1. No normalizar

La normalización consiste en organizar las tablas para que **cada dato se guarde en un único sitio**. En la mayoría de sistemas transaccionales hay que llegar, como mínimo, a la **tercera forma normal (3FN)**:

- **1FN**: cada columna guarda un valor atómico. Nada de listas separadas por comas ni columnas `telefono1`, `telefono2`, `telefono3`.
- **2FN**: si la clave primaria es compuesta, cada columna depende de la clave completa, no solo de una parte.
- **3FN**: ninguna columna depende de otra columna que no sea la clave (sin dependencias transitivas).

Un ejemplo típico de lo que pasa cuando no se hace:

```sql
CREATE TABLE pedidos (
  id             INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  cliente_id     INT UNSIGNED NOT NULL,
  cliente_nombre VARCHAR(100),   -- depende de cliente_id, no del pedido
  cliente_email  VARCHAR(255),   -- ídem
  productos      VARCHAR(500)    -- '12,45,78': rompe la 1FN
);
```

Si el cliente cambia de email, hay que actualizar todos sus pedidos y, tarde o temprano, alguno se queda con el valor antiguo. Y para saber qué pedidos incluyen el producto 45 hay que buscar dentro de un texto, sin poder usar un índice. Lo correcto es una tabla `clientes`, otra `pedidos` y una tabla intermedia `pedido_productos`.

Corregir esto con el sistema en producción implica migrar datos y tocar la aplicación en cadena, así que conviene hacerlo bien desde el principio.

Desnormalizar **a propósito** (por ejemplo, guardar un total precalculado para un informe) es legítimo, siempre que sea una decisión medida y no la consecuencia de no haber normalizado nunca.

## 2. No definir claves foráneas

Es muy habitual encontrar tablas que se relacionan "de palabra": la columna `cliente_id` existe, pero no hay ninguna `FOREIGN KEY` que la respalde. Sin ella, nada impide guardar un pedido de un cliente que no existe o borrar un cliente que tiene pedidos, y aparecen los [registros huérfanos](/blog/buscar-registros-huerfanos/).

```sql
ALTER TABLE pedidos
  ADD CONSTRAINT fk_pedidos_clientes
  FOREIGN KEY (cliente_id) REFERENCES clientes (id);
```

Una aclaración: el "relacional" de "base de datos relacional" no viene de las relaciones entre tablas, sino del modelo matemático de Codd, donde cada tabla es una *relación*. Pero ese modelo incluye la **integridad referencial**, y renunciar a ella es renunciar a una de las garantías más valiosas del motor.

## 3. No tener convenciones de nombres

Tablas en singular y en plural, en inglés y en español, `IdCliente` en una tabla y `cliente_fk` en otra, índices llamados `index_1`… No es un problema estético: un esquema con nombres coherentes **se documenta solo**, se lee más rápido, se escriben menos errores y cualquier persona nueva entiende el modelo sin preguntar.

Basta con elegir unas reglas sencillas y cumplirlas siempre. Por ejemplo:

- Tablas en plural y en `snake_case`: `clientes`, `pedido_productos`.
- Clave primaria `id`; claves foráneas `<tabla_en_singular>_id`: `cliente_id`.
- Restricciones e índices con prefijo y tablas implicadas: `fk_pedidos_clientes`, `idx_pedidos_fecha`.

## 4. No usar restricciones

Además de las claves foráneas, el motor tiene más mecanismos para proteger los datos, y se usan muy poco:

- **Tipos de datos adecuados**: fechas en `DATE` o `DATETIME`, importes en `DECIMAL`, no todo en `VARCHAR(255)`.
- **`NOT NULL`** en todo lo que sea obligatorio.
- **`UNIQUE`** para lo que no se puede repetir, como un email o un NIF.
- **`CHECK`** para reglas simples. En MySQL se aplican desde la versión 8.0.16; antes se aceptaban en la sintaxis pero se ignoraban.

```sql
ALTER TABLE pedidos
  ADD CONSTRAINT chk_pedidos_importe CHECK (importe >= 0);
```

He visto quitar estas restricciones "porque daban errores". Ese error es precisamente el motor avisando de que algo intenta guardar un dato incorrecto; si se quita la restricción, el dato incorrecto entra igual y el problema aparece después, más caro.

Los **triggers** también sirven para auditoría o validaciones más complejas, pero úsalos con moderación: son lógica oculta, difícil de probar y que añade coste a cada escritura.

## 5. No documentar

Aunque los nombres sean buenos, hay cosas que no se deducen: qué significa cada estado, en qué unidad está un importe o por qué existe una columna. MySQL permite guardar esa información en el propio esquema, que es el mejor sitio porque viaja con él:

```sql
ALTER TABLE pedidos
  MODIFY estado TINYINT UNSIGNED NOT NULL
  COMMENT '1=pendiente, 2=pagado, 3=enviado, 4=cancelado';
```

Sin documentación, cada persona interpreta los datos a su manera y los informes acaban dando resultados distintos para la misma pregunta.

## Dónde deben vivir las reglas

La aplicación puede (y debe) validar los datos para dar buenos mensajes al usuario, pero **la última palabra la tiene la base de datos**. La aplicación suele ejecutarse en varios servidores a la vez, tiene varias versiones conviviendo durante un despliegue y no es el único cliente: hay scripts, migraciones, procesos de carga y personas con acceso directo. Las reglas de integridad (claves, tipos, `NOT NULL`, `UNIQUE`, `CHECK`, claves foráneas) solo se cumplen siempre si las aplica el motor.

Eso no significa meter toda la lógica de negocio en la base de datos, sino que **la integridad de los datos no dependa de que todo el código esté bien escrito**.

## Conclusión

La base de datos no es un simple almacén donde cada problema se resuelve improvisando. Dedicar tiempo a modelarla bien al principio es lo más barato que vas a hacer en todo el proyecto.

Lo resumo en una idea que repito a menudo: **la información se gestiona desde su origen**. Si los datos son correctos donde se guardan, serán iguales en todas partes; si no, el sistema acaba siendo una gran pelota de parches.
