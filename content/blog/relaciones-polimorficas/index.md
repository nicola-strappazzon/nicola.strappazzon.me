+++
title = "¿Por qué no debes usar relaciones polimórficas?"
description = "Las relaciones polimórficas de Rails y otros ORM impiden usar claves foráneas. Por qué rompen la integridad y tres alternativas correctas en MySQL."
date = "2015-02-15"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/relaciones-polimorficas.html", "/posts/relaciones-polimorficas/"]
+++

Las relaciones polimórficas son muy cómodas en el código, sobre todo en Ruby on Rails, y por eso se usan mucho. Mi postura es clara: **en una base de datos relacional son una mala idea**, porque impiden que el motor garantice la integridad de los datos. No es una crítica a quien las usa, sino una invitación a ver el problema desde la base de datos y a conocer las alternativas.

## ¿Qué son las relaciones polimórficas?

Son una forma de relacionar una tabla con **varias tablas distintas usando una sola relación**. Se popularizaron con ActiveRecord, el ORM de Rails (`belongs_to :imageable, polymorphic: true`), y otros ORM como Laravel Eloquent o Hibernate (`@Any`) tienen equivalentes.

En lugar de una clave foránea, la tabla hija guarda dos columnas: el **identificador** del registro relacionado y el **nombre de la tabla** (o de la clase) a la que pertenece.

![Relación polimórfica: la tabla pictures se relaciona con employees y products mediante imageable_id e imageable_type](PolymorphismRelationship01.png)

En este ejemplo, una imagen puede pertenecer a un empleado o a un producto. `imageable_type` dice a qué tabla apunta (`'Employee'` o `'Product'`) e `imageable_id` dice a qué fila.

## El problema

### No hay clave foránea posible

Una clave foránea apunta siempre a **una única tabla**. Ningún gestor de bases de datos relacional ofrece una restricción de integridad referencial que apunte a una tabla u otra según el valor de una columna. Así que con una relación polimórfica:

- Puedes guardar una imagen con `imageable_id = 999` aunque no exista el empleado 999.
- Puedes borrar un producto y sus imágenes se quedan [huérfanas](/blog/buscar-registros-huerfanos/).
- Puedes guardar `imageable_type = 'Emplyee'` y nadie se queja.

La respuesta habitual es "la integridad la controla la aplicación". El problema es que la aplicación se ejecuta en varios servidores a la vez, cada petición ve los datos en un momento distinto, y no es el único cliente: hay scripts, migraciones y personas con acceso directo. **Quien tiene la última palabra sobre si un dato es válido es la base de datos**, y aquí no puede ejercerla.

### El esquema queda acoplado al código

`imageable_type` guarda nombres de clases de la aplicación. Si renombras la clase `Employee` o mueves el modelo a otro *namespace*, los datos dejan de cuadrar y hay que migrarlos. El esquema deja de describir los datos y pasa a depender de cómo está escrito el código.

### Las consultas se complican

Para listar todas las imágenes con el nombre de su dueño necesitas un `LEFT JOIN` por cada tabla posible, con la condición del tipo en cada uno:

```sql
SELECT p.id, p.name, COALESCE(e.name, pr.name) AS owner_name
FROM pictures p
LEFT JOIN employees e  ON e.id  = p.imageable_id AND p.imageable_type = 'Employee'
LEFT JOIN products  pr ON pr.id = p.imageable_id AND p.imageable_type = 'Product';
```

Cada nuevo tipo de dueño obliga a tocar todas las consultas de este estilo.

## Las alternativas

Las tres opciones siguientes permiten claves foráneas reales. Elige según el caso.

### 1. Una tabla intermedia por relación

Es la opción más limpia y la que recomiendo por defecto. Cada relación tiene su propia tabla, con sus claves foráneas:

```sql
CREATE TABLE employee_pictures (
  employee_id INT UNSIGNED NOT NULL,
  picture_id  INT UNSIGNED NOT NULL,
  PRIMARY KEY (employee_id, picture_id),
  CONSTRAINT fk_employee_pictures_employees FOREIGN KEY (employee_id) REFERENCES employees (id) ON DELETE CASCADE,
  CONSTRAINT fk_employee_pictures_pictures  FOREIGN KEY (picture_id)  REFERENCES pictures (id)  ON DELETE CASCADE
);
```

Y lo mismo con `product_pictures`. La consulta queda así:

```sql
SELECT p.*
FROM employee_pictures ep
JOIN pictures p ON p.id = ep.picture_id
WHERE ep.employee_id = 1;
```

Además, la misma imagen puede reutilizarse en varios registros si lo necesitas.

### 2. Una columna por cada tabla relacionada

Si la lista de tablas posibles es corta y estable, `pictures` puede tener una columna nullable por cada una, con su clave foránea, y un `CHECK` que obligue a rellenar exactamente una (MySQL 8.0.16 o superior):

```sql
CREATE TABLE pictures (
  id          INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  name        VARCHAR(255) NOT NULL,
  employee_id INT UNSIGNED NULL,
  product_id  INT UNSIGNED NULL,
  CONSTRAINT fk_pictures_employees FOREIGN KEY (employee_id) REFERENCES employees (id),
  CONSTRAINT fk_pictures_products  FOREIGN KEY (product_id)  REFERENCES products (id),
  CONSTRAINT chk_pictures_owner CHECK ((employee_id IS NOT NULL) + (product_id IS NOT NULL) = 1)
);
```

Un detalle de MySQL: una columna usada en un `CHECK` no puede tener acciones referenciales como `ON DELETE CASCADE` o `SET NULL` en su clave foránea. Si necesitas borrado en cascada, usa la opción 1.

### 3. Una tabla padre común

Si empleados y productos comparten el concepto de "algo que puede tener imágenes", crea una tabla `imageables` con un `id` propio, y haz que cada empleado y cada producto tenga una columna `imageable_id` con clave foránea hacia ella. `pictures` apunta a `imageables` con una clave foránea normal. Es más trabajo de diseño, pero escala bien cuando hay muchos tipos.

## ¿Y en el código?

Los ORM soportan cualquiera de estas opciones sin problema: en Rails, por ejemplo, la opción 1 es un `has_many :pictures, through: :employee_pictures`. Escribes alguna línea más de configuración, pero a cambio la base de datos protege tus datos.

## Conclusión

Las relaciones polimórficas ahorran algo de código y pagan con **integridad de datos**, un esquema acoplado a la aplicación y consultas más complicadas. Con una tabla intermedia por relación, una columna por tabla con `CHECK` o una tabla padre común, tienes la misma funcionalidad con claves foráneas reales.

Si alimentas tu sistema con datos basura, obtendrás resultados basura. Y la forma más barata de evitarlo es que la base de datos no los deje entrar.

Para profundizar:

* [Practical Object-Oriented Models in SQL](https://www.slideshare.net/billkarwin/practical-object-oriented-models-in-sql), de Bill Karwin.
* [Possible to do a MySQL foreign key to one of two possible tables?](https://stackoverflow.com/questions/441001/possible-to-do-a-mysql-foreign-key-to-one-of-two-possible-tables)
