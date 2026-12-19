+++
draft = false
title = 'Diccionario de base de datos'
+++

En el mundo de las bases de datos existe una gran variedad de términos técnicos con los que conviene estar familiarizado:

- **Asíncrono:** Quien envía no espera la confirmación del receptor y continúa con su ejecución inmediatamente. Es más rápido, pero si algo falla antes de que el receptor aplique el cambio, ese cambio se puede perder. La replicación estándar de MySQL es asíncrona.
- **Atómico:** Es la «A» del acrónimo ACID. Una transacción es atómica cuando se aplica entera o no se aplica en absoluto: aunque esté formada por varios pasos, si uno falla se deshacen todos (rollback) y la base de datos no queda a medias.
- **Catch-up:** Proceso por el que una réplica aplica los cambios que tenía pendientes hasta ponerse al día con la fuente y dejar el lag a cero.
- **CDC:** Acrónimo de Change Data Capture (captura de cambios): técnica que detecta cada cambio que se hace en una base de datos (inserciones, actualizaciones y borrados) y lo envía a otro sistema casi en tiempo real. En MySQL se suele hacer leyendo el binlog, por ejemplo para alimentar Kafka o ClickHouse.
- **Co-masters:** Dos o más servidores que aceptan escrituras y se replican entre sí, de modo que cada uno es fuente y réplica del otro.
- **Consistencia:** En ACID (la «C»), significa que una transacción lleva la base de datos de un estado válido a otro estado válido, respetando todas las reglas definidas: claves, restricciones, tipos, etc. En sistemas distribuidos (teorema CAP), significa que cualquier lectura devuelve el último dato escrito, sin importar el nodo al que se consulte.
- **Consistencia eventual:** En bases de datos distribuidas, un cambio no se ve en todos los nodos al mismo tiempo: durante un intervalo, una lectura puede devolver un dato antiguo. Si dejan de llegar escrituras, todos los nodos terminan convergiendo al mismo valor.
- **Contención:** Ocurre cuando múltiples procesos compiten por el mismo recurso (una fila bloqueada, un mutex, la CPU o el disco) y tienen que esperar a que se libere. Cuanta más contención, más se apilan los procesos y más crece el tiempo de respuesta.
- **Crawler:** Servicio que se encarga de ir extrayendo datos constantemente para que luego los procesen otros servicios. También se le llama fetcher.
- **DDL:** Acrónimo de Data Definition Language: el grupo de sentencias SQL que se usan para definir las estructuras de la base de datos, como la propia base de datos, las tablas, los índices, los triggers, las funciones o las vistas. Por ejemplo, `CREATE`, `ALTER`, `DROP` o `TRUNCATE`.
- **Deadlock:** Bloqueo mutuo: dos o más transacciones se quedan esperando a que la otra libere un recurso que necesitan, y ninguna puede avanzar. InnoDB lo detecta y cancela una de ellas (rollback) para que la otra continúe.
- **DML:** Acrónimo de Data Manipulation Language: el grupo de sentencias SQL que se usan para consultar y modificar las filas: `SELECT`, `INSERT`, `UPDATE` y `DELETE`.
- **Failover:** Cambio automático o manual a un servidor de respaldo cuando el principal falla. Por ejemplo, promover una réplica a fuente para que el servicio siga funcionando.
- **Fetcher:** Ver crawler.
- **Field:** Campo, columna o atributo.
- **Índice:** Estructura que permite encontrar filas sin recorrer toda la tabla, como el índice de un libro. Acelera las lecturas, pero ocupa espacio y hace más lentas las escrituras, porque cada cambio también actualiza el índice.
- **Lag:** Retraso de una réplica respecto a su fuente: el tiempo, o la cantidad de cambios, que le falta por aplicar para estar al día.
- **Latencia:** Tiempo que tarda una operación en completarse, desde que se pide hasta que se recibe la respuesta. Por ejemplo, el tiempo que tarda una consulta o una escritura en disco.
- **MPM:** Término creado por mí para referirme a las tres variantes de MySQL: MySQL, Percona Server y MariaDB.
- **On-premise:** Infraestructura propia, en el centro de datos de la organización y gestionada por ella; lo opuesto a la nube o al SaaS.
- **Particionado:** Dividir una tabla grande en partes más pequeñas (particiones) dentro del mismo servidor, por ejemplo por fechas, para que las consultas y el mantenimiento solo toquen la parte que necesitan.
- **Réplica:** Servidor que mantiene una copia de los datos de otro, llamado fuente (antes *master*), aplicando sus cambios. Se usa para repartir las lecturas, para hacer backups sin afectar a la fuente o como respaldo ante un fallo.
- **Resiliencia:** Capacidad de un sistema para recuperar su funcionamiento normal después de un incidente.
- **Row:** Fila, registro o tupla.
- **Sharding:** Dividir los datos entre varios servidores (shards), cada uno con una parte, por ejemplo por cliente o por rango de identificadores. Permite crecer más allá de lo que aguanta un solo servidor, a cambio de más complejidad en la aplicación y en las operaciones.
- **Sink:** Destino o «receptor final» al que se envían los datos después de generarlos, transformarlos o procesarlos. Es lo opuesto a un source (fuente), que es de donde se originan los datos.
- **Síncrono:** Quien envía se queda esperando la confirmación del receptor antes de continuar. Es más lento, pero garantiza que el cambio ha llegado a su destino. Algunos clústeres de MySQL, como Galera o Group Replication, confirman cada escritura en el resto de nodos antes de darla por buena.
- **SPoF:** Acrónimo de Single Point of Failure (punto único de fallo): un componente que, si falla, hace caer todo el sistema.
- **Tenant:** Cada cliente u organización que usa un sistema. En una arquitectura *multi-tenant*, varios clientes comparten la misma infraestructura o base de datos, con sus datos separados; en una *single-tenant*, cada cliente tiene su propio servidor o base de datos.
- **Throughput:** Cantidad de trabajo que un sistema procesa por unidad de tiempo, como consultas por segundo o filas escritas por segundo. No es lo mismo que la latencia: un sistema puede procesar mucho y aun así tardar en responder cada petición.
- **Transacción:** Conjunto de operaciones que se ejecutan en la base de datos como una unidad lógica de trabajo: o se aplican todas o ninguna (atomicidad), de modo que la transacción nunca termina en un estado intermedio.
- **Tupla:** Término del modelo relacional para referirse a un registro de una tabla. Equivale a row, pero no forma parte del léxico de SQL.
