+++
featured = true
weight = 5
title = "El teorema CAP"
description = "Qué dice de verdad el teorema CAP, por qué «elige dos de tres» es una simplificación, qué aporta PACELC y cómo se aplica a MySQL con réplicas."
date = "2016-06-12"
lastmod = "2026-12-17"
tags = ["database"]
aliases = ["/teorema-cap.html", "/posts/teorema-cap/"]
+++

En cuanto un sistema de datos deja de vivir en un solo servidor (réplicas, varios centros de datos, varios países), aparece una limitación que no se puede esquivar con más hardware: **cuando la red falla, tienes que elegir entre responder con datos posiblemente desactualizados o no responder**. Eso es, en esencia, el teorema CAP, y entenderlo bien ayuda a tomar mejores decisiones de arquitectura.

## De dónde viene

Eric Brewer lo planteó como conjetura en el año 2000, en una conferencia sobre sistemas distribuidos, y en 2002 Seth Gilbert y Nancy Lynch lo demostraron formalmente. Por eso también se le llama **teorema de Brewer**.

## Las tres propiedades

CAP habla de tres propiedades de un sistema de datos **distribuido**:

- **Consistencia (Consistency)**: cualquier lectura devuelve el resultado de la escritura más reciente, o un error. Todos los clientes ven los mismos datos, como si hubiera una única copia. El término técnico es **linealizabilidad**.
- **Disponibilidad (Availability)**: cualquier petición que llega a un nodo que funciona recibe una respuesta que no es un error, aunque no tenga por qué ser el dato más reciente.
- **Tolerancia a particiones (Partition tolerance)**: el sistema sigue funcionando aunque la red pierda o retrase mensajes entre nodos, es decir, aunque queden grupos de nodos que no pueden hablar entre sí.

Un aviso importante: la **C** de CAP **no es la C de ACID**. En ACID, consistencia significa que una transacción lleva la base de datos de un estado válido a otro, respetando sus restricciones. En CAP significa que todas las copias de los datos se ven iguales. Mezclar las dos es uno de los errores más habituales al hablar de este tema.

## "Elige dos de tres" es una simplificación

La forma clásica de explicarlo es este diagrama, con tres combinaciones posibles:

![Diagrama clásico del teorema CAP con las combinaciones CA, CP y AP](draw01.png)

Es fácil de recordar, pero engaña. En un sistema distribuido **las particiones de red no se eligen: ocurren**. Un cable, un switch, una zona de disponibilidad o una pausa larga del recolector de basura bastan para que dos nodos dejen de verse. Así que la P no es opcional, y la pregunta real es:

> **Cuando hay una partición, ¿qué prefieres: consistencia o disponibilidad?**

- **CP**: ante una partición, los nodos que no pueden garantizar que tienen el dato más reciente **dejan de responder** (o devuelven error). Prefieres no contestar a contestar mal.
- **AP**: ante una partición, todos los nodos **siguen respondiendo**, aunque algunos devuelvan datos desactualizados. Cuando la red se recupera, las diferencias hay que reconciliarlas.
- **CA**: solo es posible si no hay particiones, es decir, en un sistema **no distribuido**, como un único servidor. En cuanto añades un segundo nodo conectado por red, CA deja de ser una opción real.

El propio Brewer lo matizó en 2012 en su artículo [CAP Twelve Years Later][1]: la elección no es global ni permanente. Solo hay que tomarla **durante una partición**, que es una situación excepcional, y puede ser distinta para cada operación o tipo de dato del mismo sistema.

## PACELC: lo que pasa cuando no hay fallos

CAP solo describe el comportamiento durante una partición, pero la mayor parte del tiempo la red funciona. Daniel Abadi propuso [PACELC][2] para completarlo:

> Si hay una **P**artición, eliges entre **A** y **C**; si no (**E**lse), eliges entre **L**atencia y **C**onsistencia.

Esta segunda parte es la que notas todos los días: mantener todas las copias sincronizadas en cada escritura cuesta tiempo de red. O esperas a que las réplicas confirmen (más consistencia, más latencia), o respondes antes (menos latencia, réplicas que pueden ir por detrás).

## Cómo se ve en MySQL

Un único servidor MySQL no es un sistema distribuido, así que CAP no le aplica. Pero en cuanto añades réplicas, sí:

- **Replicación asíncrona**: el primario confirma la escritura sin esperar a las réplicas. Es una elección clara de **latencia** frente a consistencia: una lectura en una réplica puede devolver datos con unos segundos de retraso. Y si el primario cae y promocionas una réplica, puedes perder las últimas transacciones que no llegaron a replicarse.
- **Replicación semisíncrona**: el primario espera a que al menos una réplica reciba la transacción antes de confirmar. Reduce mucho el riesgo de perder datos en una conmutación a cambio de algo más de latencia.
- **Group Replication / InnoDB Cluster**: necesita mayoría para confirmar escrituras. Si una partición deja a un grupo de nodos en minoría, ese grupo **deja de aceptar escrituras**: un comportamiento tipo CP.

Por eso, en la práctica, más útil que poner una etiqueta CP o AP a una base de datos es preguntarse **cómo se comporta tu configuración concreta** cuando falla la red y cuánto retraso de réplica aceptan tus lecturas.

## Conclusión

- En un sistema distribuido las particiones van a ocurrir; la decisión real es **qué sacrificas durante una partición**: consistencia o disponibilidad.
- Fuera de las particiones, el dilema es **latencia frente a consistencia** (PACELC), y es el que más afecta al día a día.
- La C de CAP no es la C de ACID.
- La elección depende del negocio y puede ser distinta para cada dato: un saldo bancario no tolera lo mismo que un contador de "me gusta".

Si quieres profundizar, además del artículo de Brewer, recomiendo [Please stop calling databases CP or AP][3], de Martin Kleppmann.

[1]: https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/
[2]: https://en.wikipedia.org/wiki/PACELC_design_principle
[3]: https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html
