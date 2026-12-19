+++
title = "Procesos, hilos y conexiones en MySQL"
description = "Qué diferencia hay entre proceso, hilo y conexión en MySQL, por qué SHOW PROCESSLIST muestra hilos y cómo vigilar la caché de hilos."
date = "2015-02-15"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/mysql-processes-threads-connections.html", "/posts/mysql-processes-threads-connections/"]
+++

Proceso, hilo y conexión son tres términos que en MySQL se usan casi como sinónimos, y eso confunde. No son lo mismo, aunque están muy relacionados. La idea clave cabe en una línea: **MySQL es un único proceso con muchos hilos, y cada conexión de cliente tiene su propio hilo**.

## La relación entre los tres

- **Proceso**: `mysqld` es un único proceso del sistema operativo.
- **Hilos**: ese proceso es *multithreaded*. Tiene hilos internos (InnoDB, replicación, el *event scheduler*…) y un hilo por cada conexión de cliente.
- **Conexión**: cada cliente que se conecta, por TCP/IP o por *socket* Unix, recibe un hilo dedicado que atiende todas sus consultas. Cuando la conexión se cierra, el hilo se libera.

Esto es el modelo por defecto, *one thread per connection* (`thread_handling = one-thread-per-connection`). MySQL Enterprise y Percona Server ofrecen además un *thread pool*, donde un grupo fijo de hilos atiende a muchas conexiones, pero eso queda fuera de este artículo.

La confusión viene de los nombres: el comando para ver las conexiones se llama `SHOW PROCESSLIST`, cuando lo que lista son **hilos de conexión**. Es un nombre histórico, y no he encontrado una explicación oficial de por qué se eligió.

## Crear hilos cuesta: la caché de hilos

Abrir una conexión no es gratis: hay que crear un hilo, reservar su memoria y hacer la autenticación. Para aplicaciones que abren y cierran conexiones constantemente (típico de PHP sin conexiones persistentes), MySQL guarda los hilos que se liberan en una **caché de hilos** y los reutiliza para las siguientes conexiones.

Las piezas que debes conocer:

- [`thread_cache_size`](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_thread_cache_size): cuántos hilos libres se guardan. Por defecto se calcula automáticamente a partir de `max_connections` (8 + `max_connections` / 100, con un máximo de 100).
- [`Threads_cached`](https://dev.mysql.com/doc/refman/8.4/en/server-status-variables.html#statvar_Threads_cached): hilos que hay ahora mismo en la caché.
- `Threads_created`: hilos creados desde el arranque. Si crece rápido comparado con `Connections` (conexiones totales), la caché se queda corta.

## Comprobarlo en la práctica

Abre cuatro conexiones en segundo plano, cada una ejecutando `SLEEP(120)` para que se mantenga viva dos minutos:

```bash
for i in {1..4}; do
  mysql -h localhost -u root -e 'SELECT SLEEP(120);' &
done
```

Desde otra conexión, mira la lista de procesos:

```sql
mysql> SHOW PROCESSLIST;
+----+------+-----------+------+---------+------+------------+-------------------+
| Id | User | Host      | db   | Command | Time | State      | Info              |
+----+------+-----------+------+---------+------+------------+-------------------+
|  5 | root | localhost | NULL | Query   |    9 | User sleep | SELECT SLEEP(120) |
|  6 | root | localhost | NULL | Query   |    9 | User sleep | SELECT SLEEP(120) |
|  7 | root | localhost | NULL | Query   |    9 | User sleep | SELECT SLEEP(120) |
|  8 | root | localhost | NULL | Query   |    9 | User sleep | SELECT SLEEP(120) |
|  9 | root | localhost | NULL | Query   |    0 | init       | SHOW PROCESSLIST  |
+----+------+-----------+------+---------+------+------------+-------------------+
```

En MySQL 8 verás además el hilo del `event_scheduler`, que está activo por defecto. Lo he omitido en este ejemplo para que se lea mejor, así que en tu servidor los contadores pueden variar en uno.

El `Id` es el identificador de la conexión. Puedes ver el de tu propia sesión con:

```sql
SELECT CONNECTION_ID();
```

Y aquí se ve bien que conexión e hilo no son lo mismo. `performance_schema.threads` lista **todos** los hilos del servidor, también los internos, y relaciona el identificador de conexión con el hilo interno y con el hilo del sistema operativo:

```sql
SELECT THREAD_ID, PROCESSLIST_ID, THREAD_OS_ID, TYPE, NAME
FROM performance_schema.threads
ORDER BY TYPE, THREAD_ID;
```

Los hilos `FOREGROUND` con `PROCESSLIST_ID` son las conexiones que ves en `SHOW PROCESSLIST`; los `BACKGROUND` son el trabajo interno de MySQL, que no aparece en la lista de procesos.

Mientras siguen las cuatro consultas, mira los contadores de hilos:

```sql
mysql> SHOW GLOBAL STATUS LIKE 'Threads%';
+-------------------+-------+
| Variable_name     | Value |
+-------------------+-------+
| Threads_cached    | 0     |
| Threads_connected | 5     |
| Threads_created   | 5     |
| Threads_running   | 5     |
+-------------------+-------+
```

- `Threads_connected`: conexiones abiertas ahora mismo (las cuatro con `SLEEP` y la tuya).
- `Threads_running`: hilos que están ejecutando algo en este momento, no esperando al cliente.
- `Threads_created`: hilos creados desde el arranque.

Cuando terminan los `SLEEP(120)`, vuelve a mirar:

```sql
mysql> SHOW GLOBAL STATUS LIKE 'Threads%';
+-------------------+-------+
| Variable_name     | Value |
+-------------------+-------+
| Threads_cached    | 4     |
| Threads_connected | 1     |
| Threads_created   | 5     |
| Threads_running   | 1     |
+-------------------+-------+
```

Las cuatro conexiones se han cerrado, pero sus hilos no se han destruido: están en la caché (`Threads_cached = 4`) esperando a la siguiente conexión. `Threads_created` sigue en 5, y si ahora abres otra conexión no subirá, porque reutilizará uno de los hilos de la caché.

## Qué vigilar

| Variable | Tipo | Para qué |
|---|---|---|
| `max_connections` | Configuración | Máximo de conexiones simultáneas (151 por defecto). |
| `Max_used_connections` | Estado | Máximo de conexiones simultáneas alcanzado desde el arranque. Si se acerca a `max_connections`, tienes poco margen. |
| `thread_cache_size` | Configuración | Hilos libres que se guardan para reutilizar. |
| `Threads_created` / `Connections` | Estado | Proporción de conexiones que han necesitado un hilo nuevo. Si es alta, sube `thread_cache_size`. |
| `Threads_running` | Estado | Concurrencia real. Un valor sostenido muy por encima del número de núcleos indica saturación. |

Para profundizar, la documentación oficial sobre [gestión de hilos de conexión](https://dev.mysql.com/doc/refman/8.4/en/connection-threads.html).

## Conclusión

Un proceso, muchos hilos, un hilo por conexión. `SHOW PROCESSLIST` te enseña las conexiones; `performance_schema.threads`, todos los hilos. Y si tu aplicación abre y cierra conexiones sin parar, vigila `Threads_created`: un buen pool de conexiones en la aplicación y una caché de hilos bien dimensionada te ahorran trabajo inútil en el servidor.
