+++
featured = true
weight = 2
title = "Rol de un DBA"
description = "Qué hace un DBA, hoy también llamado DBRE (Database Reliability Engineer): funciones, cómo trabaja con desarrollo y operaciones y por qué sigue siendo necesario."
date = "2015-01-14"
lastmod = "2026-12-17"
tags = ["database"]
aliases = ["/rol-dba.html", "/posts/rol-dba/"]
+++

En muchas empresas el rol de DBA se ha ido diluyendo: se reparte entre el equipo de operaciones, algún desarrollador con interés por las bases de datos y, cada vez más, el proveedor de nube. Para un proyecto pequeño puede funcionar. En un proyecto grande, es un error.

Llega un momento en que el volumen de datos y el tráfico crecen tanto que **cuando algo falla, el fallo es grave y no se arregla rápido**. A partir de ahí, la prevención es lo que marca la diferencia, y prevenir requiere a alguien que dedique a la base de datos todo el tiempo que necesita.

## Del DBA al DBRE

Hoy es habitual encontrar este rol con otro nombre: **DBRE**, *Database Reliability Engineer*. El término se popularizó con el libro *Database Reliability Engineering* (Laine Campbell y Charity Majors, O'Reilly, 2017) y aplica a las bases de datos las prácticas de SRE: automatización, infraestructura como código, observabilidad y objetivos de fiabilidad medibles.

El cambio de nombre refleja un cambio real. Con los servicios gestionados como Amazon RDS o Aurora, gran parte del trabajo manual (instalar, aplicar parches, configurar copias de seguridad) lo hace el proveedor. Lo que no desaparece es lo difícil: el diseño del modelo de datos, el rendimiento de las consultas, la capacidad, las migraciones sin parada, la alta disponibilidad y la respuesta ante incidencias. El nombre ha cambiado; la responsabilidad, no.

## Saber un poco de todo

Es un rol exigente porque **tienes que saber un poco de todo**: programación, sistemas y, sobre todo, bases de datos. Y tienes que entender el negocio, porque es lo que decide qué datos importan y cómo se usan.

![Diagrama con el DBA en el centro, entre Desarrollo, Sys Admins, BI y Negocio](image.png)

**Cada empresa tiene un modelo de datos particular.** Depende del modelo de negocio, de lo que te encuentras cuando llegas, de las personas e incluso del lenguaje de programación. Por eso hay que ser flexible, hasta cierto punto.

## Con desarrollo: antes, durante y después

Lo ideal es trabajar codo a codo con los desarrolladores desde el principio:

1. **Antes de programar**, participas en el diseño del modelo de datos, pensando en el rendimiento y en la integridad de los datos.
2. **Al terminar**, revisas la *Pull Request*: el esquema, las consultas y cómo se aplicará la migración en producción.
3. **Después**, pasa por QA, que suele encontrar casos que nadie había previsto.
4. **En producción**, el trabajo no termina: hay que vigilar cómo se comporta el cambio con datos y tráfico reales.

## Con sistemas: mantener y mejorar

Cuando no estás con los desarrolladores, te dedicas a la parte de sistemas: actualizaciones, investigar por qué una réplica va con retraso, comprobar que las copias de seguridad se pueden restaurar, revisar las gráficas en busca de anomalías, ajustar la configuración y probar cosas nuevas que mejoren la plataforma. Aquí la creatividad tiene mucho margen.

## Funciones del rol

- Instalar, actualizar y aplicar parches, o planificar las actualizaciones de versión en servicios gestionados.
- Diseñar las bases de datos junto con desarrollo.
- Diseñar, automatizar y **probar** las estrategias de copia de seguridad y restauración.
- Administrar los servidores de bases de datos, su almacenamiento y su capacidad de I/O (IOPS).
- Gestionar la seguridad: usuarios, privilegios, cifrado y auditoría.
- Administrar los objetos de la base de datos: tablas, particiones, índices, vistas, eventos y procedimientos almacenados.
- Mantener mecanismos para anonimizar datos personales en las copias que usan los desarrolladores.
- Monitorizar y configurar la base de datos para obtener el mejor rendimiento.
- Investigar las incidencias, reunir información de diagnóstico y documentar las causas para evitar que se repitan.
- Evaluar y probar las nuevas funcionalidades de cada versión.
- Gestionar las migraciones de esquema y aplicarlas sin bloquear el servicio.
- Documentarlo todo.

## Un paso más: la parte de operaciones

Si además asumes parte del trabajo de operaciones, el equipo de bases de datos gana agilidad e independencia. Es justo lo que hoy se espera de un DBRE:

- Montar la monitorización y las alertas de las bases de datos.
- Implementar y mantener los balanceadores y *proxies* de bases de datos, como ProxySQL o HAProxy.
- Ofrecer una plataforma de datos para *Business Intelligence* que no cargue la base de datos de producción.
- Gestionar la infraestructura y la configuración como código, con herramientas como Terraform o Ansible.

## Conclusión

Con un nombre u otro, alguien tiene que ser responsable de que los datos estén disponibles, íntegros y respondan rápido. Cuando nadie tiene esa responsabilidad, los problemas no desaparecen: solo se descubren más tarde y en producción.
