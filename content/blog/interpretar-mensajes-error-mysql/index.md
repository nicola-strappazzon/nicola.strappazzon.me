+++
title = "Interpretar los mensajes de error de MySQL"
description = "Cómo leer un error de MySQL: código, SQLSTATE y mensaje; diferencia entre errores del servidor y del cliente, y cómo tratarlos bien desde la aplicación."
date = "2014-12-26"
lastmod = "2026-12-17"
tags = ["mysql", "errors"]
aliases = ["/interpretar-mensajes-error-mysql.html", "/posts/interpretar-mensajes-error-mysql/"]
+++

Cuando eres el responsable de la base de datos en un equipo de desarrollo, te llegan muchos errores con la pregunta *"¿esto es de MySQL?"*. A veces lo es y a veces no: puede ser configuración, red, el *driver*, el *pool* de conexiones o la propia lógica de la aplicación.

La buena noticia es que un error de MySQL trae casi todo lo que necesitas para saber de dónde viene. Solo hay que saber leerlo.

## La anatomía de un error

Un error de MySQL tiene tres partes:

```text
ERROR 1146 (42S02): Table 'shop.no_such_table' doesn't exist
      │     │       │
      │     │       └─ mensaje legible
      │     └───────── SQLSTATE (estándar SQL, 5 caracteres)
      └─────────────── código de error de MySQL
```

- **El código** es lo que identifica el error. Es estable entre versiones y es lo que debes buscar en la documentación.
- **El SQLSTATE** es un código estándar de SQL. Sus dos primeros caracteres indican la clase de error y te sirven para agrupar: `23` es una violación de integridad, `40` una transacción revertida, `08` un problema de conexión y `42` un error de sintaxis o de acceso.
- **El mensaje** es para humanos. Puede cambiar entre versiones, así que no construyas lógica sobre él.

Algunos ejemplos reales:

```text
ERROR 1045 (28000): Access denied for user 'app'@'10.0.0.5' (using password: YES)
ERROR 1040 (08004): Too many connections
ERROR 1062 (23000): Duplicate entry 'ana@example.com' for key 'users.email'
ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
ERROR 2003 (HY000): Can't connect to MySQL server on 'db.example.com:3306' (111)
ERROR 2013 (HY000): Lost connection to MySQL server during query
```

## Primero: ¿es un error de MySQL?

Antes de buscar el código, asegúrate de que el error lo ha generado MySQL y no una capa intermedia. Los *drivers* y los ORM envuelven los errores en sus propias excepciones, pero suelen conservar el código original. Por ejemplo, en Python con PyMySQL:

```text
pymysql.err.IntegrityError: (1062, "Duplicate entry 'ana@example.com' for key 'users.email'")
```

El `1062` dentro de la excepción te dice que el error viene del servidor. En cambio, un mensaje del tipo *"timeout waiting for a connection from the pool"* no tiene código de MySQL: lo genera el *pool* de conexiones de la aplicación, y la solución está en su configuración, no en la base de datos.

## Errores del servidor y errores del cliente

El rango del código te dice quién ha generado el error:

| Rango | Origen |
|---|---|
| 1 – 999 | Errores globales, compartidos por servidor y cliente |
| 1000 – 1999 y 3000 – 5999 | **Servidor** |
| 2000 – 2999 | **Cliente** (librería de conexión) |
| 10000 – 49999 | Mensajes que el servidor escribe en su *error log* |

### Errores del servidor

Los genera `mysqld` y se los envía al cliente. La mayoría tienen que ver con el SQL que has enviado: sintaxis, permisos, tablas que no existen, restricciones de integridad (`1062` duplicado, `1452` clave foránea), bloqueos (`1205` tiempo de espera agotado, `1213` *deadlock*) o límites del servidor (`1040` demasiadas conexiones). Tienes la lista completa en la [referencia de errores del servidor](https://dev.mysql.com/doc/mysql-errors/8.4/en/server-error-reference.html).

### Errores del cliente

Los genera la librería con la que te conectas, no el servidor, y casi siempre tienen que ver con **la conexión**: no se puede conectar (`2003`), se ha perdido la conexión durante una consulta (`2013`) o el servidor ha cerrado la conexión (`2006`, el famoso *"MySQL server has gone away"*). Están en la [referencia de errores del cliente](https://dev.mysql.com/doc/mysql-errors/8.4/en/client-error-reference.html).

Ojo con un detalle: no todos los *drivers* usan la librería oficial de MySQL (`libmysqlclient`). Algunos, como la gema [mysql2](https://github.com/brianmario/mysql2) de Ruby, sí la usan; otros implementan el protocolo por su cuenta. Por eso, **una actualización del *driver* o de la librería puede cambiar el comportamiento de las conexiones**: *timeouts*, reconexiones, TLS, métodos de autenticación… Mi experiencia con la gema mysql2 es que muchos problemas empiezan justo ahí, así que prueba bien cada actualización antes de llevarla a producción.

## Cómo averiguar qué significa un código

La herramienta `perror`, que viene con MySQL, te da el nombre simbólico y el mensaje de un código del servidor:

```bash
perror 1062
```

También interpreta los códigos de error del sistema operativo, que aparecen a menudo entre paréntesis en los mensajes, como el `(111)` del error `2003` de antes:

```bash
perror 13     # Permission denied
```

Y si el problema está en el arranque o en la replicación, el *error log* del servidor usa identificadores con el formato `MY-010119`, que también puedes buscar en la documentación.

## Cómo tratarlos desde la aplicación

- **Decide por el código, no por el texto.** Si quieres reaccionar a un duplicado, comprueba el código `1062`, no si el mensaje contiene *"Duplicate entry"*. El texto solo sirve para dar detalle en el log.
- **Reintenta lo que es reintentable.** Un *deadlock* (`1213`, SQLSTATE `40001`) significa que MySQL ha deshecho tu transacción: repetirla entera es lo correcto. No reintentes a ciegas un error de sintaxis o de permisos.
- **No escondas los errores.** Registra siempre el código, el SQLSTATE y el mensaje completo. "Error de base de datos" no ayuda a nadie a las tres de la madrugada.

## Antes de escalar el problema

1. **Lee el mensaje entero** y busca el código. La mayoría de las veces, el error dice exactamente qué pasa.
2. **Mira quién lo genera**: servidor, librería cliente o tu propia aplicación.
3. **Revisa qué ha cambiado**: una nueva versión del *driver*, un cambio de configuración, un despliegue.
4. **Si es de conexión, mira los logs** de ambos lados: el de la aplicación y el *error log* de MySQL.

Con eso resuelves la mayoría de los casos sin esperar a nadie, y cuando sí haga falta escalarlo, llegarás con la información que se necesita para resolverlo rápido.
