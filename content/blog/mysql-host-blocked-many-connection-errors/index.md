+++
title = "MySQL: «Host is blocked because of many connection errors»"
description = "Por qué MySQL bloquea un host por errores de conexión y cómo actuar en MySQL 8.0 y 8.4: contener el incidente subiendo max_connect_errors, encontrar la causa real y volver a dejarlo todo como estaba."
date = "2025-01-20"
lastmod = "2026-12-20"
tags = ["mysql"]
aliases = ["/mysql-host-blocked-many-connection-errors.html", "/posts/mysql-host-blocked-many-connection-errors/"]
+++

De repente, una aplicación deja de poder conectarse y en sus logs aparece esto:

```text
ERROR 1129 (HY000): Host '10.0.1.25' is blocked because of many connection errors;
unblock with 'mysqladmin flush-hosts'
```

La tentación es desbloquear, subir `max_connect_errors` a un número enorme y olvidarse. Funciona: el error desaparece. Pero el problema que lo provocaba sigue ahí, solo que ya no lo ves.

En este artículo cuento cómo lo abordo: primero **contener** el incidente para que producción siga funcionando, después **encontrar la causa** y, por último, **corregirla y deshacer** lo que hicimos para contenerlo.

## Por qué MySQL bloquea un host

MySQL guarda en la *host cache* un contador de errores por IP. Cuando un cliente abre una conexión y esta se interrumpe **durante el *handshake*** del protocolo (antes de completar la autenticación), el contador de esa IP sube. Si llega a [`max_connect_errors`](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_max_connect_errors) (100 por defecto) sin una conexión correcta entre medias, MySQL bloquea esa IP hasta que se vacíe la caché. Una conexión correcta pone el contador a cero.

Es una protección pensada contra clientes rotos o ataques, pero en la práctica suele dispararse por causas legítimas:

- **Saturación del servidor**: cuando MySQL llega a `max_connections`, los clientes agotan sus timeouts y abortan conexiones a medio establecer.
- **Health checks TCP** de balanceadores o proxies que abren el puerto 3306 y cierran sin completar el handshake. Cada comprobación cuenta como un error.
- **Problemas de red**: cortes, paquetes perdidos o firewalls que cierran conexiones a mitad del handshake.

Las contraseñas incorrectas no cuentan para el bloqueo: solo los errores durante el handshake.

En todos los casos, el bloqueo es un **síntoma**. Algo está haciendo que las conexiones se aborten, y eso es lo que hay que encontrar.

## Un incidente real

![Gráfica de una incidencia: pico de Connection_errors_max_connections, seguido de Aborted_connects hasta el desbloqueo y el aumento de max_connect_errors](incident20250120_02.png)

La gráfica resume lo que pasó:

1. Un pico de [`Connection_errors_max_connections`](https://dev.mysql.com/doc/refman/8.4/en/server-status-variables.html#statvar_Connection_errors_max_connections) (rojo): el servidor llegó a su máximo de conexiones.
2. A partir de ahí, una serie continua de [`Aborted_connects`](https://dev.mysql.com/doc/refman/8.4/en/server-status-variables.html#statvar_Aborted_connects) (amarillo): intentos de conexión fallidos que siguieron mientras el host estaba bloqueado, mucho después de que el pico hubiera pasado.
3. El corte llega cuando vaciamos la *host cache* y subimos `max_connect_errors` (violeta).

Ese tercer paso **no resolvió nada: contuvo el incidente**. La aplicación volvió a conectarse y nos dio margen para investigar sin presión. Unos días después encontramos la causa: **un job en PHP que no cerraba bien sus conexiones**. Cada ejecución dejaba conexiones abiertas que se acumulaban hasta llegar a `max_connections`; a partir de ahí, las conexiones nuevas se abortaban y el host acababa bloqueado.

Si nos hubiéramos quedado en el paso tres, el job seguiría saturando el servidor de vez en cuando, y con `max_connect_errors` alto ni siquiera nos habríamos enterado.

## Primero, contener

El objetivo aquí no es arreglar nada, sino que producción vuelva a funcionar y siga funcionando mientras investigas.

**Antes de tocar nada, guarda el estado de la *host cache***. Al vaciarla se pierde, y es tu mejor pista:

```sql
SELECT IP, HOST, SUM_CONNECT_ERRORS, COUNT_HANDSHAKE_ERRORS,
       FIRST_ERROR_SEEN, LAST_ERROR_SEEN
FROM performance_schema.host_cache
ORDER BY SUM_CONNECT_ERRORS DESC;
```

`SUM_CONNECT_ERRORS` es el contador que se compara con `max_connect_errors`.

**Desbloquea** vaciando la caché. No afecta a las conexiones abiertas ni a los datos:

```sql
TRUNCATE TABLE performance_schema.host_cache;
```

Requiere el privilegio `DROP` sobre esa tabla. `FLUSH HOSTS`, que verás en muchos artículos, está obsoleto desde MySQL 8.0.23 y se eliminó en 8.4. También puedes usar lo que sugiere el propio mensaje de error:

```bash
mysqladmin -h <HOST> -P <PORT> -u <USER> -p flush-hosts
```

**Sube la tolerancia**, si el bloqueo se repite y todavía no sabes por qué:

```sql
SET GLOBAL max_connect_errors = 10000;
```

Uso `SET GLOBAL` a propósito: se aplica en caliente pero se pierde al reiniciar, así no se queda puesto para siempre sin que nadie lo decida. Si necesitas que sobreviva a un reinicio mientras dura la investigación, usa `SET PERSIST`, pero apúntalo para revertirlo.

Con la tolerancia alta, las conexiones se siguen abortando; simplemente MySQL tarda más en bloquear. Así que, mientras dure:

- **Vigila las métricas** y pon alertas sobre `Aborted_connects`, `Connection_errors_max_connections`, [`Connection_errors_host_blocked`](https://dev.mysql.com/doc/refman/8.4/en/server-status-variables.html#statvar_Connection_errors_host_blocked) y `SUM_CONNECT_ERRORS`. Si siguen subiendo, el problema sigue ahí.
- **No vacíes la *host cache* de forma automática**, por ejemplo con un evento programado: borrarías justo los datos que necesitas para encontrar la causa.

## Después, encontrar la causa

Empieza por los contadores globales:

```sql
SHOW GLOBAL STATUS LIKE 'Connection_errors%';
SHOW GLOBAL STATUS LIKE 'Aborted_connects';
```

Si `Connection_errors_max_connections` sube, el servidor se está quedando sin conexiones. Mira quién las tiene abiertas y cuánto tiempo llevan sin hacer nada:

```sql
SELECT USER, HOST, DB, COMMAND, TIME
FROM information_schema.PROCESSLIST
WHERE COMMAND = 'Sleep'
ORDER BY TIME DESC
LIMIT 50;
```

Muchas conexiones en `Sleep` de un mismo usuario o servidor, con tiempos que no paran de crecer, apuntan a un proceso que no las cierra. Así encontramos el job en PHP.

Para ver el motivo exacto de cada conexión abortada, sube temporalmente el nivel de detalle del log de errores (por defecto es 2):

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

Cuando termines, vuelve a dejarlo en 2: el nivel 3 genera mucho ruido.

## Por último, corregir y deshacer

Según lo que encuentres:

- **Conexiones que no se cierran**, como nuestro job en PHP: asegúrate de que cada proceso cierra sus conexiones, también cuando falla, y de que el pool de la aplicación está bien configurado. `wait_timeout` ayuda a limpiar conexiones olvidadas, pero no sustituye a cerrarlas bien.
- **Saturación**: dimensiona `max_connections` y el pool de conexiones, o pon delante un proxy como ProxySQL para multiplexar conexiones.
- **Health checks TCP**: configúralos para que hagan una conexión MySQL completa. ProxySQL, por ejemplo, monitoriza los servidores con conexiones reales.
- **Red**: revisa cortes, paquetes perdidos y firewalls que cierren conexiones a medias.

Con la causa corregida, deshaz la contención y devuelve `max_connect_errors` a su valor:

```sql
SET GLOBAL max_connect_errors = 100;
```

Si las métricas se mantienen tranquilas con el valor normal, el problema está resuelto de verdad.

Existe otra opción, `host_cache_size = 0`, que desactiva la *host cache* y con ella el bloqueo. No la recomiendo: es otra forma de dejar de ver el síntoma, pierdes la información de `performance_schema.host_cache` y, si no tienes `skip_name_resolve` activado, el servidor hará una resolución DNS en cada conexión.

## Conclusión

El bloqueo de host casi nunca es el problema real, sino el aviso de que algo está abortando conexiones. Subir `max_connect_errors` es una buena forma de **ganar tiempo** sin afectar a producción, pero solo eso: contiene el incidente, no lo resuelve. Guarda el estado, desbloquea, vigila las métricas, busca la causa, corrígela y, cuando esté resuelto, deja `max_connect_errors` como estaba.
