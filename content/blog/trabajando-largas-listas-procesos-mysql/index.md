+++
title = "Filtrar listas largas en la consola de MySQL con pager"
description = "Usa el comando pager del cliente mysql para filtrar y ordenar SHOW PROCESSLIST o SHOW TABLES con grep, sort o less sin salir de la consola."
date = "2015-01-07"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/trabajando-largas-listas-procesos-mysql.html", "/posts/trabajando-largas-listas-procesos-mysql/"]
+++

Si trabajas en la terminal, te habrá pasado: lanzas `SHOW PROCESSLIST` en un servidor con cientos de conexiones y la salida no cabe en la pantalla. Necesitas encontrar la consulta que bloquea, las conexiones de un usuario o las que llevan horas dormidas, y la lista no ayuda.

El cliente `mysql` tiene un comando poco conocido que lo resuelve: **`pager`**. Envía la salida de cada consulta a un comando del sistema, así que puedes filtrarla con `grep`, ordenarla con `sort` o paginarla con `less`, sin salir de la consola. Funciona en Linux y macOS (en Windows, el cliente no soporta `pager`).

## Filtrar con grep

Por ejemplo, para ver solo las conexiones que **no** están en estado `Sleep`:

```sql
mysql> pager grep -v Sleep
PAGER set to 'grep -v Sleep'
mysql> SHOW PROCESSLIST;
+--------+---------+-----------+------+---------+-------+-------+------------------+
| Id     | User    | Host      | db   | Command | Time  | State | Info             |
+--------+---------+-----------+------+---------+-------+-------+------------------+
| 109530 | root    | localhost | NULL | Query   |     0 | init  | SHOW PROCESSLIST |
```

`pager` también tiene una forma corta, `\P`: `\P grep -v Sleep` hace lo mismo.

## Filtrar y ordenar

Ahora, las conexiones dormidas ordenadas por tiempo, de mayor a menor. Como la salida usa `|` como separador de columnas, `sort` puede ordenar por la columna `Time`, que es el campo 7 (el primero es el vacío que hay antes del primer `|`):

```sql
mysql> pager grep Sleep | sort -t '|' -k 7 -n -r
PAGER set to 'grep Sleep | sort -t '|' -k 7 -n -r'
mysql> SHOW PROCESSLIST;
| 7550471 | app | 10.65.54.110:53481   | demo  | Sleep | 9559 |      | NULL |
| 7550429 | app | 10.65.54.110:53479   | demo  | Sleep | 8877 |      | NULL |
| 7560240 | app | 10.33.181.84:57960   | demo  | Sleep | 2029 |      | NULL |
| 7560214 | app | 10.33.181.84:57955   | demo  | Sleep | 1058 |      | NULL |
| 7560993 | app | 10.33.181.84:58083   | demo  | Sleep |  616 |      | NULL |
| 7548835 | app | 10.36.142.140:39371  | demo  | Sleep |  225 |      | NULL |
| 7548697 | app | 10.36.142.140:39350  | demo  | Sleep |  211 |      | NULL |
| 7555321 | app | 10.65.19.225:45810   | demo  | Sleep |  208 |      | NULL |
| 7562608 | app | 10.65.19.225:47517   | demo  | Sleep |  109 |      | NULL |
| 5517613 | app | localhost:25380      | mysql | Sleep |    7 |      | NULL |
| 7562775 | app | 10.250.249.182:42425 | demo  | Sleep |    5 |      | NULL |
| 7562774 | app | 10.250.249.182:42424 | demo  | Sleep |    5 |      | NULL |
| 7562679 | app | 10.250.249.182:42370 | demo  | Sleep |    1 |      | NULL |
```

De un vistazo ves que hay conexiones dormidas desde hace más de dos horas: candidatas a revisar el pool de conexiones de esa aplicación o el `wait_timeout`.

Otro ejemplo: buscar las tablas temporales que deja `pt-online-schema-change` de [Percona Toolkit](https://www.percona.com/software/database-tools/percona-toolkit) cuando un `ALTER` se interrumpe. Se llaman `_<tabla>_new` y `_<tabla>_old`:

```sql
mysql> pager grep -E '_(new|old) '
PAGER set to 'grep -E '_(new|old) ''
mysql> SHOW TABLES;
| _users_old                         |
| _acl_new                           |
```

## Paginar sin romper las líneas

Mi uso favorito para tablas anchas: `less` sin cortar las líneas, con scroll horizontal.

```sql
mysql> pager less -SFX
```

`-S` no parte las líneas largas, `-F` sale directamente si la salida cabe en una pantalla y `-X` deja el resultado visible en la terminal al salir.

## Quitar el pager

Para volver a la salida normal, usa `nopager` (o su forma corta, `\n`):

```sql
mysql> nopager
PAGER set to stdout
```

También puedes ejecutar `pager` sin argumentos, que vuelve al pager por defecto (la salida estándar, si no configuraste otro).

Si quieres un pager fijo, puedes arrancar el cliente con `mysql --pager='less -SFX'` o ponerlo en tu `~/.my.cnf`:

```ini
[mysql]
pager = less -SFX
```

## ¿Y por qué no un WHERE?

Para muchas de estas búsquedas también puedes usar SQL. `SHOW TABLES` admite `LIKE` y `WHERE`, y la lista de procesos se puede consultar como una tabla (`performance_schema.processlist` desde MySQL 8.0.22; en versiones anteriores, `information_schema.PROCESSLIST`):

```sql
SELECT id, user, host, db, command, time, state, LEFT(info, 80) AS info
FROM performance_schema.processlist
WHERE command <> 'Sleep'
ORDER BY time DESC;
```

Es la opción correcta para scripts, monitorización o filtros complejos. `pager` gana cuando estás en medio de una incidencia y quieres filtrar la salida de cualquier comando, incluido `SHOW ENGINE INNODB STATUS`, con las herramientas de terminal que ya conoces.

## Conclusión

`pager` convierte la consola de `mysql` en una pieza más de tu terminal: `grep` para filtrar, `sort` para ordenar, `less` para navegar. Son cinco segundos de configuración que, en una incidencia con cientos de conexiones, te ahorran mucho tiempo.
