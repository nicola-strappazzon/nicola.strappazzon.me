---
title: "Ingeniero de bases de datos"
description: "Nicola Strappazzon, ingeniero de bases de datos con más de 20 años de experiencia en MySQL, ProxySQL, Kafka y ClickHouse: escalado, arquitectura de datos y analítica en tiempo real. Proyectos, artículos, hobbies y consultoría."
aliases: ["/about/"]

cta_short: "Consultoría"

hero:
  eyebrow: "Ingeniero de bases de datos · Barcelona"
  title: "Hola, soy Nicola. Llevo más de 20 años haciendo que las bases de datos aguanten."
  lead: "Trabajo con MySQL, ProxySQL, Kafka y ClickHouse en sistemas con mucho tráfico: escalado, arquitectura de datos y analítica en tiempo real. Aquí cuento lo que hago, lo que he construido y lo que me gusta. Y si necesitas ayuda con todo lo anterior, también hago consultoría."
  primary: "Lo que hago"
  secondary: "Consultoría"
  photo_alt: "Foto de Nicola Strappazzon"

clients:
  title: "Empresas con las que he trabajado"

tech:
  eyebrow: "Lo que hago"
  title: "Bases de datos que escalan"
  lead: "MySQL y ProxySQL son mi núcleo y donde más profundo llego. Y cuando la analítica ya no cabe en MySQL, la llevo a Kafka y ClickHouse: una combinación que escala muy bien."
  principle: "No hay una arquitectura que sirva para todo: depende del modelo de negocio y del problema a resolver. Por eso primero entiendo qué necesitas y solo después elijo la tecnología."
  points:
    - "Escalado: réplicas, particionado, sharding y dividir bases de datos que ya no pueden crecer"
    - "Arquitectura de datos en tiempo real con Kafka y ClickHouse"
    - "Rendimiento: consultas, índices, motor y sistema operativo"
    - "Fiabilidad: alta disponibilidad, backups, observabilidad y migraciones sin parar el servicio"
  items:
    - { name: "MySQL", detail: "Hasta 8.4 LTS, Percona Server, MariaDB, Amazon RDS y Aurora" }
    - { name: "ProxySQL", detail: "Balanceo, enrutado lectura/escritura, failover y caché de consultas" }
    - { name: "ClickHouse", detail: "Analítica en tiempo real, ingesta de millones de eventos y modelado de datos" }
  also: "Para el streaming de datos trabajo con Kafka y Redpanda. También tengo experiencia en producción con PostgreSQL y Elasticsearch, en AWS, Azure, servidores dedicados o Kubernetes."

cases:
  eyebrow: "Resultados"
  title: "Resultados medibles"
  lead: "Resultados de proyectos que he liderado o en los que he participado a lo largo de mi carrera, tanto en equipos internos como de consultor. Por confidencialidad, no indico la empresa de cada caso."
  challenge_label: "Reto"
  solution_label: "Mi aportación"
  items:
    - metric: "10×"
      label: "más rendimiento"
      sector: "Plataforma educativa global"
      challenge: "Un servicio crítico, con miles de peticiones por segundo, se degradaba con cada pico de uso."
      solution: "Localicé el cuello de botella en la base de datos y lideré la refactorización. Una actualización segura de servidores redujo además los costes un 25 %."
    - metric: "−95 %"
      label: "en costes de datos"
      sector: "SaaS de analítica en tiempo real"
      challenge: "Una infraestructura de datos cara y difícil de operar, con millones de eventos por segundo y procesos nocturnos que acumulaban retrasos."
      solution: "Modernicé la infraestructura por iteraciones, sin parar el servicio. Los retrasos del procesamiento nocturno bajaron un 99 %."
    - metric: "−50 %"
      label: "en costes de infraestructura"
      sector: "Distribución de contenido digital"
      challenge: "Bases de datos en servidores propios, costosas de mantener y sin visibilidad de lo que pasaba."
      solution: "Migré la base de datos a la nube y monté un sistema de observabilidad. El esfuerzo de mantenimiento bajó un 30 %."

career:
  eyebrow: "Quién soy"
  title: "Sobre mí"
  role: "Ingeniero de bases de datos y arquitectura de datos"
  paragraphs:
    - "Soy licenciado en Computación y llevo más de 20 años dedicado a las bases de datos: empecé como desarrollador y he sido DBA, Database Reliability Engineer y responsable técnico de datos en empresas con mucho tráfico y grandes volúmenes de datos, en la nube y en servidores dedicados."
    - "He diseñado arquitecturas de datos en tiempo real que procesan millones de eventos por segundo, he ayudado a dividir bases de datos que ya no podían crecer más y he coordinado equipos de ingeniería y administración de bases de datos."
    - "Escribo sobre bases de datos desde 2010. Cuando no estoy con MySQL, probablemente estoy programando en Go o montando algún circuito de electrónica."
  motto: "Los problemas se resuelven desde su origen. Y el origen, casi siempre, son los datos: si alimentas un sistema con basura, obtendrás basura."
  links:
    - { label: "LinkedIn", key: "linkedin" }
    - { label: "GitHub", key: "github" }

oss:
  eyebrow: "Proyectos"
  title: "Lo que he construido"
  lead: "Cuando un problema se repite, lo convierto en una herramienta. Todas son open source: puedes revisar cada línea antes de ejecutarlas."
  more: "Ver todas en GitHub"
  items:
    - { name: "mysql-chunker", url: "https://github.com/nicola-strappazzon/mysql-chunker", text: "Modifica o borra grandes volúmenes de datos por lotes, con pausas entre ellos, sin bloquear la tabla ni disparar el retraso de las réplicas." }
    - { name: "skeely", url: "https://github.com/debeando/skeely", text: "Linter de esquemas para MySQL: detecta errores comunes en el modelo de datos durante la revisión de migraciones, antes de que lleguen a producción." }
    - { name: "conduit", url: "https://github.com/nicola-strappazzon/conduit", text: "Acceso a bases de datos privadas mediante túneles de AWS SSM o Azure Bastion, sin puertos SSH públicos ni claves que gestionar." }
    - { name: "dacfy", url: "https://github.com/nicola-strappazzon/dacfy", text: "Data as Code para ClickHouse: bases de datos, tablas y vistas materializadas, con su carga y backfill, definidas en un YAML y desplegadas en un paso." }
    - { name: "go-tinybird", url: "https://github.com/the-hotels-network/go-tinybird", text: "Módulo de Go para la API de Tinybird: consultas en paralelo, envío de eventos, respuestas en JSON, NDJSON o CSV y mocks para los tests." }
    - { name: "mysql-parquet", url: "https://github.com/nicola-strappazzon/mysql-parquet", text: "Exporta datos de MySQL a ficheros Parquet para analítica y data lakes." }
    - { name: "password-manager", url: "https://github.com/nicola-strappazzon/password-manager", text: "Gestor de contraseñas de línea de comandos en Go: cifrado con OpenPGP, llaves YubiKey, 2FA/TOTP y servidor MCP para usarlo desde clientes de IA." }
    - { name: "keyboard", url: "https://github.com/nicola-strappazzon/keyboard", text: "Teclado ortolineal programable, de perfil muy bajo y con luz RGB, diseñado y construido por mí. Hardware y diseño abiertos, explicados paso a paso." }
    - { name: "CH552", url: "https://github.com/nicola-strappazzon/CH552", text: "Ejemplos en C, circuitos y notas para el microcontrolador CH552G, con USB nativo y bootloader integrado: firmware sin programador externo." }

posts:
  eyebrow: "Artículos"
  title: "Lo último que he escrito"
  more: "Ver todos los artículos"

consulting:
  eyebrow: "Consultoría"
  title: "¿Necesitas ayuda con tu base de datos?"
  lead: "Además de mi trabajo, acepto algunos proyectos de consultoría a la vez."
  services:
    - { icon: "ha", title: "Escalado y arquitectura de datos", text: "Réplicas, particionado y sharding, ProxySQL, alta disponibilidad y separar una base de datos monolítica cuando ya no da más." }
    - { icon: "stream", title: "Datos en tiempo real", text: "Sacar la analítica de la base de datos transaccional con Kafka o Redpanda, captura de cambios (CDC) desde MySQL y ClickHouse." }
    - { icon: "speed", title: "Rendimiento y costes", text: "Consultas lentas, índices, tuning del motor y dimensionado de instancias, midiendo antes y después de cada cambio." }
    - { icon: "audit", title: "Auditoría y buenas prácticas", text: "Configuración, modelo de datos, seguridad, backups y replicación, con un informe priorizado y un plan de acción." }
    - { icon: "code", title: "IA y bases de datos, con criterio", text: "Reviso esquemas, consultas y migraciones generados por IA, y diseño accesos seguros y auditables para agentes conectados por MCP." }
  principles_title: "Cómo trabajo"
  principles:
    - { title: "Cambios sin parar el negocio", text: "Priorizo operaciones online y un plan de vuelta atrás para cada intervención." }
    - { title: "Sin dependencias", text: "Documento y explico cada cambio. Tu equipo entiende su base de datos y no depende de mí." }
    - { title: "Confidencialidad", text: "Accesos mínimos, auditables y bajo acuerdo de confidencialidad (NDA) si lo necesitas." }
    - { title: "Uno más del equipo", text: "Me integro en tu Slack, tus repositorios y tu forma de trabajar, en español, inglés o italiano." }

faq:
  eyebrow: "Consultoría"
  title: "Lo que suelen preguntarme"
  items:
    - { q: "¿Cómo empezamos?", a: "Con una llamada de 30 minutos, sin coste, para entender tu sistema, tus problemas y tus objetivos. Después analizo métricas, configuración y consultas reales, te propongo cambios priorizados por impacto y riesgo, los aplicamos juntos de forma segura y mido el resultado. Todo queda documentado para tu equipo." }
    - { q: "¿Cuánto cuesta?", a: "Depende del alcance, y lo acordamos en la primera reunión, en cuanto entiendo qué necesitas. Las auditorías y los proyectos concretos van a precio cerrado." }
    - { q: "¿Trabajas solo? ¿Qué pasa si no estás disponible?", a: "Sí, trabajo por mi cuenta, y eso significa que hablas siempre con quien hace el trabajo. Para que no dependas de mí, todo queda documentado en tus repositorios y tu equipo conoce cada cambio. Las ausencias se avisan con antelación y la cobertura del soporte queda pactada en el contrato." }
    - { q: "¿Cuál es tu disponibilidad?", a: "Acepto un número limitado de proyectos a la vez, para dedicar a cada uno la atención que necesita. El alcance, los plazos y las franjas de trabajo se acuerdan desde el principio, y las reuniones con tu equipo se programan con antelación. No ofrezco guardias 24/7 ni atiendo urgencias sin un acuerdo previo." }
    - { q: "¿Necesitas acceso a nuestros servidores? ¿Cómo lo gestionas?", a: "Sí, pero siempre por los canales que tú controlas: la seguridad es lo primero. Lo habitual es que me des acceso a un equipo o escritorio virtual de tu empresa, con tu inicio de sesión corporativo (SSO y doble factor), desde el que llego a la base de datos por AWS Systems Manager (SSM), Azure Bastion o tu VPN. Nada de puertos abiertos ni contraseñas compartidas: un usuario nominal, con permisos de lectura y escritura para la auditoría y el trabajo (o solo de lectura para un análisis inicial), que tu equipo puede auditar y revocar en cualquier momento. Si tu política lo requiere, también puedo trabajar solo con métricas, logs y salidas que tu equipo me comparta." }
    - { q: "¿Dónde puede estar alojada nuestra base de datos?", a: "En cualquier sitio: Amazon Web Services (RDS, Aurora, EC2), Microsoft Azure, servidores dedicados o tu propio centro de datos, con o sin Kubernetes." }
    - { q: "¿Qué bases de datos soportas?", a: "Mi núcleo es MySQL (incluidos Percona Server, MariaDB, RDS y Aurora) junto con ProxySQL. Para analítica y datos en tiempo real trabajo con Kafka y ClickHouse. Además, tengo experiencia en producción con PostgreSQL y Elasticsearch." }
    - { q: "¿Usas IA con los datos de nuestra empresa?", a: "Solo si me lo autorizas y en las condiciones que acordemos. Lo más habitual es que la empresa me dé acceso a sus propias herramientas de IA corporativas, por ejemplo su cuenta de Claude para empresas: así los datos se quedan dentro de sus contratos y políticas de privacidad, y no en cuentas externas. Trabajo con métricas, logs y estructuras siempre que es posible, nunca envío datos sensibles a servicios externos sin tu permiso y toda conclusión la reviso yo." }
    - { q: "¿Puedes ayudarnos a optimizar los costes de infraestructura?", a: "Sí. Reviso consultas, índices, configuración y dimensionado para que la infraestructura se ajuste a la carga real. Según el caso, eso supone ahorrar o invertir mejor para crecer sin sobresaltos." }

contact:
  title: "Hablemos de tu base de datos"
  text: "Cuéntame qué está pasando y te responderé con los siguientes pasos."
  hint: "Para ir al grano, incluye: versión de MySQL, dónde está alojada (RDS, Aurora, servidor propio…), el síntoma y desde cuándo ocurre."
  button: "Escríbeme"
  subject: "Consulta sobre consultoría de bases de datos"

hobbies:
  eyebrow: "Fuera del trabajo"
  title: "Notas y hobbies"
  lead: "Lo que hago por puro gusto y las notas que guardo para no olvidarlas."
  items:
    - { name: "Electrónica", url: "/hobby/electronic/", text: "Mi hobby: circuitos, componentes y experimentos con microcontroladores, con las notas en limpio para los curiosos." }
    - { name: "Wiki", url: "/wiki/", text: "Notas técnicas cortas de cosas que me han funcionado: Git, Go, Docker, Linux y más." }
    - { name: "Cultura", url: "/cultura/", text: "Libros, música y otro material que me ha servido de inspiración." }

footer:
  tagline: "Ingeniero de bases de datos"
  more_title: "Notas y hobbies"
---
