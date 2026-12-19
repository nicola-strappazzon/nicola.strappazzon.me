+++
featured = true
weight = 1
title = "El mito del código agnóstico a la base de datos"
description = "Un ORM no te da portabilidad gratis ni te libera de conocer tu base de datos. Dónde falla la promesa del código agnóstico, cuándo sí tiene sentido y cómo usarlo bien."
date = "2020-06-27"
lastmod = "2026-12-17"
tags = ["database"]
aliases = ["/mito-codigo-agnostico-base-datos.html", "/posts/codigo-agnostico-base-datos/"]
+++

Seguro que lo has oído en más de una reunión: *"el código debe ser agnóstico a la base de datos"*. Suena a buena práctica y nadie lo discute, pero cada uno lo entiende a su manera.

Vamos al grano: **el mito no es usar un ORM**. Yo también los uso. El mito es creer que una capa de abstracción te da **portabilidad gratis** y que, gracias a ella, **no necesitas conocer la base de datos** que tienes debajo. Las dos cosas son falsas, y salen caras.

## Qué significa "agnóstico"

En software, "agnóstico" significa que algo **no depende** de una tecnología concreta. Aplicado a los datos, es la promesa de escribir el código una vez y que funcione igual con MySQL, PostgreSQL o lo que venga.

Para cumplirla existen varias capas, y conviene no mezclarlas porque hacen cosas distintas:

- **Drivers y APIs de conexión** (ODBC, JDBC, PDO, ADO.NET): unifican *cómo te conectas* y envías consultas, pero **no traducen el SQL**. Si escribes SQL de MySQL, sigue siendo SQL de MySQL.
- **Capas de abstracción del SQL** (DBAL, *query builders*): generan el SQL adecuado para cada motor a partir de una API común.
- **ORM** (Hibernate, Doctrine, Django ORM, ActiveRecord, Prisma…): además de lo anterior, **mapean tablas a objetos** y deciden por ti qué consultas se ejecutan y cuándo.

Cuanto más arriba estás en esta lista, más cómodo es desarrollar y menos controlas lo que llega a la base de datos.

## La promesa: SQL estándar y portabilidad

En teoría, el SQL ya debería ser portable: está estandarizado por ANSI e ISO desde 1986. En la práctica, todos los motores implementan lo básico de forma parecida y luego **cada uno añade sus propias extensiones**, que es donde está lo interesante: funciones, tipos de datos, índices especiales, formas de hacer *upserts*…

Las capas de abstracción nacieron para tapar esas diferencias, y tuvieron mucho éxito por una razón comprensible: permiten trabajar con datos sin salir de tu lenguaje de programación y sin aprender SQL a fondo. El problema es que **tapar las diferencias no las elimina**.

## Dónde falla

### 1. La portabilidad casi nunca se usa

Si estás haciendo un blog, cambiar de MySQL a PostgreSQL puede ser cuestión de tocar la configuración. En una empresa con un sistema en producción, **cambiar de motor es un proyecto**, no un cambio de configuración: aprobar el riesgo, migrar y transformar datos, adaptar tipos y *collations*, revisar comportamientos distintos, probar todo y planificar el corte sin parar el negocio. Un ORM te ahorra una pequeña parte de ese trabajo.

En más de 15 años he visto muchas más aplicaciones sufrir por no aprovechar su base de datos que aplicaciones que hayan cambiado de motor gracias a ser "agnósticas".

### 2. Renuncias a lo que hace bueno a tu motor

Un ejemplo sencillo: sumar stock a un producto, o crearlo si no existe. Cada motor tiene su forma eficiente y atómica de hacerlo.

En MySQL (8.0.19 o superior):

```sql
INSERT INTO stock (sku, qty) VALUES ('A1', 5) AS new
ON DUPLICATE KEY UPDATE qty = stock.qty + new.qty;
```

En PostgreSQL:

```sql
INSERT INTO stock (sku, qty) VALUES ('A1', 5)
ON CONFLICT (sku) DO UPDATE SET qty = stock.qty + EXCLUDED.qty;
```

Un código "agnóstico" mal entendido suele acabar haciendo un `SELECT` y luego un `INSERT` o un `UPDATE` desde la aplicación: **dos viajes a la base de datos** y una condición de carrera cuando dos peticiones llegan a la vez. Lo mismo pasa con columnas generadas, índices parciales, funciones JSON, particionado o `RETURNING`: si te limitas al mínimo común denominador, pagas el precio en rendimiento y en errores.

### 3. No ves las consultas que se ejecutan

El clásico problema **N+1**: un bucle que parece inofensivo en el código…

```python
for pedido in Pedido.objects.all():      # 1 consulta
    print(pedido.cliente.nombre)         # +1 consulta por cada pedido
```

…genera 1 consulta para los pedidos y otra más por cada pedido para traer su cliente. Con 10 pedidos en desarrollo no se nota; con 50.000 en producción, la página tarda segundos. Lo correcto es una única consulta con `JOIN` (en Django, `select_related("cliente")`), pero para darte cuenta tienes que **mirar el SQL que genera el ORM**.

### 4. Esquemas al mínimo común denominador

Para "no atarse" a un motor, se diseñan esquemas pobres: sin claves foráneas, fechas guardadas como texto, `VARCHAR(255)` para todo, sin restricciones ni tipos adecuados. La base de datos deja de proteger la integridad de los datos y esa responsabilidad pasa al código, que es justo donde más fácil se rompe.

### 5. Los tests mienten

Es habitual probar con SQLite y desplegar en MySQL. Pero no se comportan igual: SQLite no respeta la longitud de un `VARCHAR`, es muy permisivo con los tipos y compara textos de otra forma. Con la *collation* por defecto de MySQL, `'a' = 'A'` es verdadero; en SQLite, no. Resultado: **los tests pasan y producción falla**.

## Cuándo sí tiene sentido

No quiero que se entienda como "los ORM son malos". Tienen mucho sentido:

- Para el **CRUD del día a día**, que es la mayor parte del código.
- Para **arrancar rápido** un proyecto y validar una idea.
- Para **productos que se instalan en casa del cliente**, donde de verdad tienes que soportar varios motores.

Y una aclaración: usar el **mismo lenguaje de programación** para hablar con MySQL, Redis, Kafka o Elasticsearch es muy práctico, pero no es código agnóstico. Es justo lo contrario: usas el cliente específico de cada uno para lo que mejor sabe hacer. **Mismo lenguaje, sí; misma abstracción para todo, no.**

## Cómo lo recomiendo hacer

1. **Usa el ORM para lo sencillo** y escribe SQL propio para las consultas críticas o complejas, sin complejos.
2. **Aísla el SQL específico** del motor en una capa de acceso a datos o repositorio. Ese es el "agnóstico" razonable: aislar las dependencias, no ignorarlas.
3. **Mira el SQL generado**: activa el log de consultas en desarrollo, pasa `EXPLAIN` a las consultas importantes y revisa el *slow log* en producción.
4. **Prueba con el mismo motor y versión que en producción**, por ejemplo con un contenedor, no con SQLite.
5. **Elige el motor a propósito** y aprovecha sus ventajas: no existe uno que lo haga todo bien.
6. **Revisa el código que genera la IA**: los asistentes tienden a producir código de ORM genérico que funciona en desarrollo y no siempre escala.

## Conclusión

"Agnóstico" viene del griego y significa *sin conocimiento*. Tu código puede serlo; **tú no**. Una capa de abstracción es una herramienta excelente si sabes qué hace por debajo, y una fuente de problemas si la usas para no tener que saberlo.
