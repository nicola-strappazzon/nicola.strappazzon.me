+++
title = "MySQL y los timeouts en consultas largas"
description = "Por qué se cortan las consultas largas de BI y data science contra MySQL, qué timeout está actuando en cada caso y cómo ajustarlo solo en tu sesión."
date = "2020-05-16"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/mysql-timeouts.html", "/posts/mysql-timeouts/"]
+++

Es un clásico con los equipos de **business intelligence, data science y similares**: lanzan una consulta grande contra MySQL y, al cabo de un rato, reciben un `Lost connection to MySQL server during query` o algo parecido. Antes de pedir que "suban los timeouts del servidor", conviene entender por qué pasa y qué timeout está actuando, porque normalmente se arregla en tu lado y solo en tu sesión.

## Por qué se corta la conexión

Las causas más habituales:

- **La red**: si te conectas desde casa o desde la oficina a una base de datos en la nube, pasas por tu ISP, una VPN, NAT y firewalls. Cualquiera de ellos puede cortar una conexión que lleva un rato sin tráfico, y eso no lo controlas desde MySQL.
- **Demasiados datos de una vez**: traerte un mes entero en una sola consulta. Trocéala, por ejemplo por día, y obtendrás consultas más rápidas y reintentables.
- **Consultas lentas**: falta un índice, la consulta está mal planteada o espera un bloqueo. La solución es la misma: arreglar la consulta o traer trozos más pequeños.
- **Estás en una base de datos transaccional**: sus timeouts están pensados para una aplicación web, donde una petición no debería tardar más de unos segundos, no para extracciones de horas.

## Qué timeout está actuando

Primero mira qué valores tienes en tu sesión:

```sql
SELECT @@SESSION.net_write_timeout,
       @@SESSION.net_read_timeout,
       @@SESSION.wait_timeout,
       @@SESSION.interactive_timeout,
       @@SESSION.max_execution_time;
```

Cada conexión hereda los valores globales al conectarse, pero puedes cambiarlos solo para tu sesión. Esto es lo que significa cada uno (los valores por defecto son los de MySQL 8.0 y 8.4):

| Variable | Por defecto | Qué controla |
|---|---|---|
| `net_write_timeout` | 60 s | Cuánto espera el servidor a que el cliente acepte los datos que le está enviando. Salta cuando el cliente lee el resultado más despacio de lo que el servidor lo produce. |
| `net_read_timeout` | 30 s | Cuánto espera el servidor a recibir datos del cliente (por ejemplo, en un `LOAD DATA LOCAL`). |
| `wait_timeout` | 28800 s | Cuánto tiempo puede estar **inactiva** una conexión, entre consulta y consulta, antes de que el servidor la cierre. |
| `interactive_timeout` | 28800 s | Lo mismo para clientes interactivos, como la consola `mysql`. |
| `max_execution_time` | 0 (sin límite) | Tiempo máximo de ejecución de un `SELECT`, en **milisegundos**. |

Un error frecuente es subir `wait_timeout` para que no se corte una consulta larga. **No sirve**: `wait_timeout` solo cuenta el tiempo de inactividad entre consultas, no la duración de una consulta en ejecución.

En el caso típico de BI, el que salta es `net_write_timeout`: la herramienta de cliente va procesando filas mientras las recibe, tarda en leer, el servidor no puede seguir enviando y aborta. Súbelo solo en tu sesión:

```sql
SET SESSION net_write_timeout = 600;
SELECT * FROM book WHERE year BETWEEN 2000 AND 2001;
```

Si tu herramienta abre conexiones nuevas automáticamente, es mejor configurarlo en la cadena de conexión o en el script de inicio de sesión de la herramienta, para que se aplique a todas.

No te olvides del **lado del cliente**: muchos drivers tienen su propio timeout de lectura (en JDBC, `socketTimeout`; en los conectores de Python, `read_timeout` o similar) y lo mismo pasa con proxies y balanceadores. Si el corte se produce siempre al mismo número de segundos, busca qué componente tiene ese valor configurado.

Cambiar estas variables en tu sesión no afecta al resto de conexiones. Lo que no recomiendo es tocar los valores globales de un servidor de producción para resolver el problema de un único usuario.

## Lecturas largas sin molestar a producción

Una consulta de lectura larga en InnoDB no bloquea filas: los `SELECT` normales usan lecturas consistentes, sin bloqueos, tanto en `REPEATABLE READ` (el nivel por defecto) como en `READ COMMITTED`. Por eso cambiar a `READ UNCOMMITTED` no hace la consulta más ligera y, a cambio, te puede devolver datos que nunca llegaron a confirmarse. No lo uses para esto.

Lo que sí afecta a producción es la **duración**:

- Mientras dura la consulta (o la transacción, si la dejas abierta), InnoDB tiene que conservar las versiones antiguas de las filas que tu consulta podría necesitar. La purga se retrasa, crece la *history list length* y el servidor entero se resiente.
- La consulta mantiene un *metadata lock* sobre las tablas que lee. Un `ALTER TABLE` que llegue mientras tanto se queda esperando, y detrás de él todas las consultas nuevas sobre esa tabla.

Así que las recomendaciones son:

1. **Trocea** las extracciones en consultas cortas.
2. **No dejes transacciones abiertas**: activa `autocommit` en tu herramienta o cierra la transacción al terminar.
3. **Lee de una réplica** dedicada a analítica siempre que puedas, no del servidor principal.
4. Si ninguna consulta debería pasar de cierto tiempo, ponle un límite con `max_execution_time`, en la sesión o en la propia consulta con `/*+ MAX_EXECUTION_TIME(60000) */`.

## Conclusión

Antes de pedir que suban los timeouts del servidor, identifica cuál salta: casi siempre es `net_write_timeout` o un timeout del cliente o de la red. Ajústalo en tu sesión, trocea las consultas y lee de una réplica. Tu consulta terminará y producción ni se enterará.
