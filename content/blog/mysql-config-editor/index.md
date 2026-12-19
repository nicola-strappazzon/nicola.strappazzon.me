+++
title = "Seguridad en MySQL con mysql_config_editor"
description = "Cómo usar mysql_config_editor y --login-path para no escribir contraseñas de MySQL en la línea de comandos, qué protege de verdad y cuáles son sus límites."
date = "2015-07-23"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/mysql-config-editor.html", "/posts/mysql-config-editor/"]
+++

Escribir la contraseña de MySQL en la línea de comandos es una mala costumbre muy extendida. `mysql_config_editor` es una herramienta que viene con MySQL desde la versión 5.6.6 y que te permite dejar de hacerlo con muy poco esfuerzo: guardas las credenciales una vez y luego te conectas por nombre.

No es una caja fuerte, y más abajo explico por qué, pero quita las contraseñas de los sitios donde más se filtran.

## El problema

Esta es la forma habitual de conectarse:

```bash
mysql -h production.db.example.com -u admin -pmypass
```

El propio cliente te avisa de que no es buena idea:

```text
mysql: [Warning] Using a password on the command line interface can be insecure.
```

Esa contraseña acaba en el historial de la *shell*, en *scripts* que se suben al repositorio, en alias, en logs de herramientas de automatización y, durante un instante, en la lista de procesos del sistema.

## La solución: `--login-path`

Primero guardas una configuración con un nombre, en este caso `production`:

```bash
mysql_config_editor set --login-path=production \
  --host=production.db.example.com \
  --user=admin \
  --password
```

La opción `--password` no acepta la contraseña como argumento: te la pide por teclado, precisamente para que no quede escrita en ningún sitio. También puedes añadir `--port` o `--socket`.

A partir de ahí, te conectas así:

```bash
mysql --login-path=production
```

Y funciona igual con el resto de clientes de MySQL que leen ficheros de opciones, como `mysqldump` o `mysqladmin`, lo que viene muy bien en *scripts* de copias de seguridad o de mantenimiento:

```bash
mysqldump --login-path=production --single-transaction shop > shop.sql
```

## Gestionar las configuraciones

```bash
mysql_config_editor print --all                    # lista todas (la contraseña sale como *****)
mysql_config_editor print --login-path=production  # muestra solo una
mysql_config_editor remove --login-path=production # borra una
mysql_config_editor reset                          # borra todas
```

Un truco: si guardas una configuración sin `--login-path`, se guarda en el grupo `[client]` y la usan por defecto todos los clientes. Así, en tu máquina de trabajo, un simple `mysql` ya se conecta donde quieres.

## Lo que protege y lo que no

Las credenciales se guardan en el fichero `~/.mylogin.cnf`. Ese fichero **está ofuscado, no cifrado de forma segura**: la clave para descifrarlo está dentro del propio fichero, y la herramienta `my_print_defaults` con la opción `--show` puede mostrar la contraseña en claro. Cualquiera que pueda leer el fichero puede obtener la contraseña.

Por tanto, `mysql_config_editor`:

- **Sí protege** frente a contraseñas en el historial, en *scripts*, en repositorios, en la lista de procesos y frente a alguien que mira tu pantalla.
- **No protege** frente a alguien con acceso a tu usuario del sistema o a una copia de tu directorio personal.

Por eso conviene combinarlo con algunas medidas básicas:

- Asegúrate de que el fichero solo lo puede leer tu usuario (`chmod 600 ~/.mylogin.cnf`; la herramienta ya lo crea así).
- No uses `root` para el trabajo diario: crea usuarios con los privilegios justos para cada tarea.
- En servidores, para tareas locales, valora la autenticación por *socket* (`auth_socket`), que no necesita contraseña.
- En la nube, aprovecha la autenticación con IAM o un gestor de secretos en lugar de contraseñas fijas.
- Si usas MySQL Shell (`mysqlsh`), tiene su propio almacén de credenciales que puede apoyarse en el llavero del sistema operativo.

## Conclusión

`mysql_config_editor` no convierte tus credenciales en algo inviolable, pero elimina de un plumazo la forma más común de filtrarlas: escribirlas en la línea de comandos. Cuesta un minuto configurarlo y mejora mucho tu día a día.

Tienes todas las opciones en la [documentación oficial de mysql_config_editor](https://dev.mysql.com/doc/refman/8.4/en/mysql-config-editor.html).
