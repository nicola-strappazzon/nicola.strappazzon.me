+++
title = "Monitorizar y resolver problemas de replicación en MySQL"
description = "Cómo leer SHOW REPLICA STATUS, distinguir una replicación rota de una retrasada, saltar errores con y sin GTID y encontrar la causa del retraso."
date = "2016-03-05"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/monitorizar-resolver-problemas-replicacion-mysql.html", "/posts/monitorizar-resolver-problemas-replicacion-mysql/"]
+++

Montar una réplica en MySQL es fácil. Mantenerla sana es otra cosa: cuando falla, casi siempre es por configuración, por el hardware, por la red o por cómo escribe la aplicación. En este artículo te cuento cómo saber qué le pasa a una réplica y cómo actuar.

Los problemas de replicación caen en dos grandes grupos:

1. **La replicación se ha detenido** por un error.
2. **La replicación funciona pero va con retraso**.

Los comandos y nombres de este artículo son los de MySQL 8.0.22 o superior y 8.4 LTS, que usan la terminología *source/replica* (origen/réplica). En versiones anteriores, el equivalente es `SHOW SLAVE STATUS`, `START SLAVE`, `Seconds_Behind_Master`, etc.

## Para qué sirven las réplicas

- **Repartir la carga**: escrituras en el origen y lecturas en las réplicas. Ojo: MySQL no lo hace solo. O la aplicación decide a qué servidor manda cada consulta, o pones delante un proxy como ProxySQL que lo haga por ella.
- **Aislar cargas pesadas**: informes, analítica o exportaciones en una réplica dedicada, sin afectar a producción.
- **Alta disponibilidad**: promocionar una réplica a origen si el origen cae.
- **Recuperar datos con una réplica retrasada**: una réplica que aplica los cambios con, por ejemplo, una hora de retraso te permite rescatar datos antes de que llegue un `DELETE` desastroso. Se configura con `SOURCE_DELAY`:

```sql
STOP REPLICA;
CHANGE REPLICATION SOURCE TO SOURCE_DELAY = 3600;
START REPLICA;
```

También se puede montar origen-origen (dos nodos que se replican mutuamente), pero escribir en los dos a la vez da problemas en cuanto la aplicación no está pensada para ello: conflictos de claves, autoincrementales, orden de las escrituras… Si lo usas, escribe solo en uno.

## Cómo ver el estado

En cada réplica (el estado es individual de cada una):

```sql
SHOW REPLICA STATUS\G
```

Los campos que más importan:

| Campo | Qué indica |
|---|---|
| `Replica_IO_Running` | `Yes` si el hilo receptor está conectado al origen y descargando eventos. |
| `Replica_SQL_Running` | `Yes` si el hilo aplicador está ejecutando los eventos. |
| `Seconds_Behind_Source` | Retraso estimado **en segundos**. `NULL` si alguno de los hilos está parado. |
| `Last_IO_Error` | Último error del hilo receptor (conexión, credenciales, binlog purgado…). |
| `Last_SQL_Error` | Último error del hilo aplicador y la sentencia o evento que lo provocó. |
| `Retrieved_Gtid_Set` / `Executed_Gtid_Set` | Con GTID: qué transacciones se han recibido y cuáles se han aplicado. |

La misma información, más fácil de filtrar y monitorizar, está en Performance Schema:

```sql
SELECT CHANNEL_NAME, SERVICE_STATE, LAST_ERROR_NUMBER, LAST_ERROR_MESSAGE
FROM performance_schema.replication_connection_status;

SELECT CHANNEL_NAME, WORKER_ID, SERVICE_STATE, LAST_ERROR_NUMBER, LAST_ERROR_MESSAGE
FROM performance_schema.replication_applier_status_by_worker;
```

La segunda consulta es especialmente útil con réplica multihilo (`replica_parallel_workers`, que desde 8.0.27 vale 4 por defecto), porque `SHOW REPLICA STATUS` solo resume el error y aquí ves qué *worker* falló y por qué.

## Replicación detenida

Si `Replica_SQL_Running` o `Replica_IO_Running` están en `No`, la replicación está parada. Causas habituales:

- **Datos distintos entre origen y réplica**: alguien escribió directamente en la réplica, o se restauró mal. Es la causa número uno. Configura las réplicas con `super_read_only = ON` para que nadie pueda escribir en ellas por error.
- **Configuración distinta**: `sql_mode`, versiones, *collations* o filtros de replicación diferentes hacen que una sentencia que funciona en el origen falle en la réplica.
- **Problemas de red o de acceso**: el hilo receptor no puede conectar, el usuario de replicación ha cambiado o el origen ya ha purgado los binlogs que la réplica necesita (`Last_IO_Error` lo dice claramente).

### Saltar un error

Antes de nada: **saltar un error no lo arregla**. Descartas una transacción en la réplica y, desde ese momento, sus datos son distintos a los del origen. Hazlo solo si entiendes qué transacción estás descartando, apunta el error y luego corrige los datos.

**Sin GTID**, saltas el siguiente evento así:

```sql
STOP REPLICA;
SET GLOBAL sql_replica_skip_counter = 1;  -- sql_slave_skip_counter antes de 8.0.26
START REPLICA;
SHOW REPLICA STATUS\G
```

**Con GTID** (lo habitual hoy), `sql_replica_skip_counter` no funciona. Hay que "aplicar" una transacción vacía con el GTID que falla, que lo ves en `Last_SQL_Error` o comparando `Retrieved_Gtid_Set` con `Executed_Gtid_Set`:

```sql
STOP REPLICA;
SET GTID_NEXT = '3e11fa47-71ca-11e1-9e33-c80aa9429562:42';
BEGIN; COMMIT;
SET GTID_NEXT = 'AUTOMATIC';
START REPLICA;
```

Después, compara y repara los datos. Para eso uso `pt-table-checksum` y `pt-table-sync` de Percona Toolkit, que detectan y corrigen diferencias tabla a tabla. Si las diferencias son grandes, suele ser más rápido y seguro reconstruir la réplica desde una copia del origen.

## Replicación con retraso

Para entender el retraso hay que saber cómo funciona la replicación por dentro. En la réplica trabajan dos tipos de hilo:

- **Receptor (I/O thread)**: se conecta al origen, lee los eventos de su *binary log* y los guarda en un log local, el **relay log**. Se corresponde con `Replica_IO_Running`.
- **Aplicador (SQL thread)**: lee el relay log y ejecuta los cambios en la réplica, con uno o varios *workers*. Se corresponde con `Replica_SQL_Running`.

Lo primero es saber **en cuál de los dos está el cuello de botella**:

- Si el relay log está al día con el origen pero `Seconds_Behind_Source` crece, el problema es el **aplicador**.
- Si la réplica va descargando eventos más despacio de lo que el origen los genera, el problema es el **receptor**, casi siempre la red: enlace saturado, latencia entre regiones o una interfaz de red insuficiente para el volumen de binlog.

Para compararlo, mira en `SHOW REPLICA STATUS` las posiciones `Source_Log_File`/`Read_Source_Log_Pos` (lo descargado) y `Relay_Source_Log_File`/`Exec_Source_Log_Pos` (lo aplicado), o los GTID sets, y compáralas con `SHOW BINARY LOG STATUS` (8.4) o `SHOW MASTER STATUS` (8.0) en el origen.

En la práctica, el cuello de botella suele estar en el aplicador. Las causas más frecuentes:

- **Transacciones enormes**: un `UPDATE` o `DELETE` de millones de filas se ejecuta en el origen en paralelo con todo lo demás, pero en la réplica es un único bloque que tiene que aplicarse entero. Hazlas por lotes.
- **Tablas sin clave primaria**: con replicación basada en filas (`binlog_format = ROW`, el valor por defecto), cada fila modificada en una tabla sin PK ni índice único puede suponer un recorrido completo de la tabla en la réplica. Es una de las causas de retraso más graves y más fáciles de evitar.
- **Réplica más débil que el origen**: menos CPU, discos más lentos, menos `innodb_buffer_pool_size` o una configuración de durabilidad distinta.
- **Poca paralelización**: revisa `replica_parallel_workers` y que `replica_preserve_commit_order` y `binlog_transaction_dependency_tracking = WRITESET` (8.0; en 8.4 es el comportamiento por defecto) estén bien configurados.
- **Cargas pesadas en la réplica**: consultas de informes que compiten por I/O y CPU con el aplicador, o que bloquean con *metadata locks* un `ALTER TABLE` que llega por replicación.

Un detalle sobre `Seconds_Behind_Source`: se calcula comparando la marca de tiempo del evento que se está aplicando con el reloj de la réplica. Es útil, pero no es exacto: puede marcar 0 mientras el receptor va retrasado, y da saltos con transacciones largas. Si necesitas una medida fiable para alertas, usa una tabla de *heartbeat* (por ejemplo, con `pt-heartbeat`) o las marcas de tiempo de `performance_schema.replication_applier_status_by_worker`.

## Conclusión

Ante un problema de replicación:

1. Mira `SHOW REPLICA STATUS\G`: ¿está **parada** o **retrasada**?
2. Si está parada, lee `Last_IO_Error` o `Last_SQL_Error`. No saltes errores a ciegas: cada salto es una inconsistencia que tendrás que reparar.
3. Si está retrasada, averigua si el cuello de botella es el **receptor** (red) o el **aplicador** (transacciones grandes, tablas sin PK, hardware o paralelismo).
4. Prevén: réplicas en `super_read_only`, PK en todas las tablas, transacciones por lotes y monitorización del retraso.

Más información en la documentación oficial sobre [replicación retrasada](https://dev.mysql.com/doc/refman/8.4/en/replication-delayed.html) y sobre [SHOW REPLICA STATUS](https://dev.mysql.com/doc/refman/8.4/en/show-replica-status.html).
