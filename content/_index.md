---
title: "Ingeniero de bases de datos"
description: "Nicola Strappazzon, ingeniero de bases de datos con más de 20 años de experiencia, especializado en MySQL y ProxySQL: rendimiento, fiabilidad, escalado y arquitectura. Proyectos, artículos y hobbies."
aliases: ["/about/"]


hero:
  eyebrow: "Ingeniero de bases de datos · Barcelona"
  title: "Hola, soy Nicola. Llevo más de 20 años haciendo que las bases de datos aguanten."
  lead: "Me especializo en bases de datos open source con sistemas de mucho tráfico. No me quedo en la base de datos: miro cómo la usa todo el sistema y, si hace falta un cambio en la arquitectura se trabaja para que sea rápida, fiable y pueda crecer. Aquí cuento lo que hago, lo que he construido y lo que me gusta. Si crees que puedo encajar en tu equipo o ayudarte con un proyecto, escríbeme."
  tags: ["MySQL", "MariaDB", "ProxySQL", "PostgreSQL", "ClickHouse", "AWS", "Go"]
  primary: "Lo que hago"
  secondary: "Contacto"
  photo_alt: "Foto de Nicola Strappazzon"

clients:
  title: "Empresas con las que he trabajado"

tech:
  eyebrow: "Lo que hago"
  title: "Rendimiento, fiabilidad y arquitectura"
  lead: "MySQL, MariaDB, PostgreSQL y ProxySQL son mi fuerte. Y cuando la analítica no se sostiene con las transaccionales las llevo a ClickHouse con eventos: juntos forman una combinación que escala muy bien."
  principle: "No hay una arquitectura que sirva para todo: depende del modelo de negocio y del problema a resolver. Por eso primero entiendo qué necesitas y luego la estrategia."
  points:
    - "Rendimiento: consultas, índices, modelo, motor y sistema operativo"
    - "Fiabilidad: alta disponibilidad, backups, observabilidad y migraciones sin parar el servicio"
    - "Escalado: réplicas, particionado, sharding y dividir bases de datos que ya no pueden crecer"
    - "Arquitectura: ir más allá de la base de datos (cómo la usa la aplicación, qué datos van a dónde) y rediseñar cuando el problema no se arregla con tuning"
  items:
    - { name: "MySQL, MariaDB, PostgreSQL", detail: "Toda la fuente de la verdad en una transaccional" }
    - { name: "ProxySQL", detail: "Balanceo, enrutado lectura/escritura, failover y caché de consultas" }
    - { name: "ClickHouse", detail: "Analítica en tiempo real, ingesta de grandes volúmenes de eventos y modelado de datos" }
  also: "Como complemento, para el streaming de datos trabajo con Kafka y Redpanda."

cases:
  eyebrow: "Experiencia"
  title: "Algunos proyectos en los que he trabajado"
  lead: "Proyectos de mi carrera que he liderado o en los que he participado, casi siempre en equipo. Por confidencialidad, no nombro la empresa."
  challenge_label: "Situación"
  solution_label: "Qué hice"
  items:
    - sector: "Plataforma educativa global"
      challenge: "Un servicio crítico, con miles de peticiones por segundo, se degradaba con cada pico de uso."
      solution: "Con el equipo, localizamos el cuello de botella en la base de datos y lideré su refactorización. También planifiqué una actualización de servidores que redujo los costes alrededor de un 25 %."
    - sector: "SaaS de analítica en tiempo real"
      challenge: "Una infraestructura de datos cara y difícil de operar, con un volumen de eventos cada vez mayor en MySQL y procesos nocturnos que acumulaban retrasos."
      solution: "Junto al equipo de datos, llevamos la analítica de MySQL a ClickHouse por iteraciones y sin parar el servicio. Los costes bajaron mucho y los procesos nocturnos dejaron de acumular retrasos."
    - sector: "Distribución de contenido digital"
      challenge: "Bases de datos en servidores propios, costosas de mantener y sin visibilidad de lo que pasaba."
      solution: "Migré la base de datos a la nube y monté un sistema de observabilidad. Los costes de infraestructura bajaron a la mitad y el mantenimiento se volvió más llevadero."

career:
  eyebrow: "Quién soy"
  title: "Sobre mí"
  role: "Ingeniero de bases de datos y arquitectura de datos"
  paragraphs:
    - "Soy licenciado en Computación y llevo más de 20 años dedicado a las bases de datos: empecé como desarrollador y he sido DBA, Database Reliability Engineer y responsable técnico de datos en empresas con mucho tráfico y grandes volúmenes de datos, en la nube y en servidores dedicados."
    - "Soy de los DBA que no se quedan en la base de datos: cuando el problema está en cómo se usa, trabajo con los equipos de desarrollo para cambiar la arquitectura. He diseñado arquitecturas de datos en tiempo real para grandes volúmenes de eventos, he ayudado a dividir bases de datos que ya no podían crecer más y he coordinado equipos de ingeniería y administración de bases de datos."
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

help:
  eyebrow: "Colaborar"
  title: "Cómo puedo ayudarte"
  lead: "Ya sea dentro de un equipo o en un proyecto concreto, estos son los temas en los que más puedo aportar."
  topics:
    - "Escalado y arquitectura: réplicas, particionado, sharding, ProxySQL y alta disponibilidad"
    - "Datos en tiempo real: sacar la analítica de la base de datos transaccional con Kafka y ClickHouse"
    - "Rendimiento y costes: consultas, índices, tuning del motor y dimensionado, midiendo antes y después"
    - "Auditoría y buenas prácticas: configuración, modelo de datos, seguridad, backups y replicación"
    - "IA y bases de datos: revisar lo que genera la IA y diseñar accesos seguros para agentes"
  principles_title: "Cómo trabajo"
  principles:
    - { title: "Cambios sin parar el negocio", text: "Priorizo operaciones online y un plan de vuelta atrás para cada intervención." }
    - { title: "Sin dependencias", text: "Documento y explico cada cambio, para que el equipo entienda su base de datos." }
    - { title: "Seguridad primero", text: "Solo lectura para analizar; permisos temporales y limitados para intervenir. Cada cambio, documentado y registrado." }
    - { title: "IA con criterio", text: "Solo con herramientas autorizadas por la empresa, sin enviar datos sensibles fuera y revisando cada conclusión." }

contact:
  title: "¿Hablamos?"
  text: "Una oferta, un proyecto o una duda sobre bases de datos: escríbeme y te respondo."
  button: "Escríbeme"
  subject: "Contacto desde nicola.strappazzon.me"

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
