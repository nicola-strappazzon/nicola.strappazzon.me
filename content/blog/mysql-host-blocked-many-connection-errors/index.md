+++
title = "MySQL: «Host is blocked because of many connection errors»"
description = "Por qué MySQL bloquea un host por errores de conexión, cómo desbloquearlo en MySQL 8.0 y 8.4 y cómo evitar que vuelva a pasar sin sobreingeniería."
date = "2025-01-20"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/mysql-host-blocked-many-connection-errors.html", "/posts/mysql-host-blocked-many-connection-errors/"]
+++

De repente, una aplicación deja de poder conectarse y en sus logs aparece esto:

```text
ERROR 1129 (HY000): Host '10.0.1.25' is blocked because of many connection errors;
unblock with 'mysqladmin flush-hosts'
```

MySQL ha bloqueado la IP del cliente porque ha acumulado demasiados intentos de conexión fallidos. Te explico por qué ocurre, cómo desbloquearlo en el momento y cómo evitar que se repita con lo que ya trae MySQL, sin sobreingeniería.

## Por qué MySQL bloquea un host

MySQL guarda en la *host cache* un contador de errores por IP. Cuando un cliente abre una conexión y esta se interrumpe **durante el *handshake*** del protocolo (antes de completar la autenticación), el contador de esa IP sube. Si llega a [`max_connect_errors`](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_max_connect_errors) (100 por defecto) sin una conexión correcta entre medias, MySQL bloquea esa IP hasta que se vacíe la caché. Una conexión correcta pone el contador a cero.

Es una protección pensada contra clientes rotos o ataques, pero en la práctica suele dispararse por causas legítimas:

- **Health checks TCP** de balanceadores o proxies que abren el puerto 3306 y cierran sin completar el handshake. Cada comprobación cuenta como un error.
- **Saturación del servidor**: cuando MySQL va muy cargado o llega a `max_connections`, los clientes empiezan a agotar sus timeouts y a abortar conexiones a medio establecer.
- **Problemas de red**: cortes, paquetes perdidos o firewalls que cierran conexiones a mitad del handshake.

Ojo a un detalle importante: las contraseñas incorrectas y los errores de *Too many connections* **no** cuentan para el bloqueo. Solo cuentan los errores del protocolo durante el handshake.

## Un ejemplo real

![Gráfica de una incidencia: pico de Connection_errors_max_connections, seguido de Aborted_connects hasta el desbloqueo y el aumento de max_connect_errors](incident20250120_02.png)

En la gráfica se ve la secuencia completa de una incidencia:

1. Un pico de [`Connection_errors_max_connections`](https://dev.mysql.com/doc/refman/8.4/en/server-status-variables.html#statvar_Connection_errors_max_connections) (rojo): el servidor llega a su máximo de conexiones.
2. A partir de ahí, una serie continua de [`Aborted_connects`](https://dev.mysql.com/doc/refman/8.4/en/server-status-variables.html#statvar_Aborted_connects) (amarillo): son los intentos de conexión rechazados, ya con el host bloqueado.
3. Termina cuando se vacía la *host cache* y se sube `max_connect_errors` (violeta) para aumentar la tolerancia.

Lo que enseña la gráfica es que el bloqueo es una consecuencia: la saturación provoca conexiones abortadas, las conexiones abortadas superan `max_connect_errors` y el host queda bloqueado mucho después de que el pico haya pasado.

## Diagnóstico

Los contadores globales:

```sql
SHOW GLOBAL STATUS LIKE 'Connection_errors%';
SHOW GLOBAL STATUS LIKE 'Aborted_connects';
SHOW GLOBAL VARIABLES LIKE 'max_connect_errors';
```

El detalle por IP está en la tabla [`host_cache`](https://dev.mysql.com/doc/refman/8.4/en/host-cache.html) de Performance Schema (disponible desde MySQL 5.6). `SUM_CONNECT_ERRORS` es el contador que se compara con `max_connect_errors`:

```sql
SELECT IP, HOST, SUM_CONNECT_ERRORS, COUNT_HANDSHAKE_ERRORS,
       FIRST_ERROR_SEEN, LAST_ERROR_SEEN
FROM performance_schema.host_cache
ORDER BY SUM_CONNECT_ERRORS DESC;
```

Para ver el motivo exacto de cada conexión abortada, sube temporalmente el nivel de detalle del log de errores (por defecto es 2) para que registre también los mensajes informativos:

```sql
SET GLOBAL log_error_verbosity = 3;
```

Y consúltalo desde SQL (MySQL 8.0.22 o superior):

```sql
SELECT LOGGED, PRIO, ERROR_CODE, DATA
FROM performance_schema.error_log
ORDER BY LOGGED DESC
LIMIT 50;
```

Cuando termines de investigar, vuelve a dejarlo en 2: el nivel 3 genera mucho ruido.

## Solución inmediata: desbloquear

Vaciar la *host cache* desbloquea todos los hosts y pone los contadores a cero. No afecta a las conexiones abiertas ni a los datos. Funciona desde MySQL 5.6 y es la forma recomendada en 8.0 y 8.4:

```sql
TRUNCATE TABLE performance_schema.host_cache;
```

Requiere el privilegio `DROP` sobre esa tabla. `FLUSH HOSTS`, que es lo que verás en muchos artículos, está obsoleto desde MySQL 8.0.23 y ya no existe en 8.4. También puedes hacerlo desde la terminal:

```bash
mysqladmin -h <HOST> -P <PORT> -u <USER> -p flush-hosts
```

## Solución preventiva

Lo primero es corregir la causa si la conoces: configurar los health checks para que hagan una conexión MySQL completa (o usar un proxy como ProxySQL, que monitoriza los servidores con conexiones reales), dimensionar `max_connections` y el pool de conexiones de la aplicación, o revisar la red.

Además, te propongo dos medidas sencillas.

### 1. Subir max_connect_errors

Con un valor alto, un pico puntual de errores no basta para bloquear a tus propias aplicaciones:

```sql
SET PERSIST max_connect_errors = 1000000;
```

`SET PERSIST` aplica el cambio en caliente y lo guarda para los siguientes reinicios.

### 2. Vaciar la host cache periódicamente

Como red de seguridad, un evento de MySQL (el equivalente a un *cron* dentro del servidor) que vacíe la caché cada cierto tiempo. Así los contadores nunca acumulan errores de días:

```sql
CREATE DATABASE IF NOT EXISTS dba;

CREATE EVENT dba.ev_flush_hosts
  ON SCHEDULE EVERY 24 HOUR STARTS '2025-01-01 00:00:00'
  ON COMPLETION NOT PRESERVE
  ENABLE
  DO TRUNCATE TABLE performance_schema.host_cache;
```

Te recomiendo crear el evento en un esquema propio de administración, como `dba`, y no en el esquema de sistema `mysql`. El evento se ejecuta con los privilegios de quien lo crea, que necesita el privilegio `DROP` sobre `performance_schema.host_cache`. Puedes reducir el intervalo si los errores se acumulan rápido.

Por último, comprueba que el planificador de eventos está activo (lo está por defecto desde MySQL 8.0):

```sql
SHOW GLOBAL VARIABLES LIKE 'event_scheduler';
```

Existe una tercera opción, `host_cache_size = 0`, que desactiva la *host cache* y con ella el bloqueo. No la recomiendo como primera medida: pierdes la información de diagnóstico de `performance_schema.host_cache` y, si no tienes `skip_name_resolve` activado, el servidor hará una resolución DNS en cada conexión.

## Conclusión

El bloqueo de host casi nunca es el problema real, sino el síntoma de conexiones que se abortan: health checks mal configurados, saturación o red. Desbloquea con `TRUNCATE TABLE performance_schema.host_cache`, busca la causa en `host_cache` y en el log de errores, y deja como red de seguridad un `max_connect_errors` alto y un evento que vacíe la caché periódicamente.
