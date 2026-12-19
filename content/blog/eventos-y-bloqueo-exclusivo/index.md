+++
title = "Eventos y bloqueo exclusivo en MySQL"
description = "Cómo evitar que un evento de MySQL lance ejecuciones solapadas de un procedimiento lento usando GET_LOCK y RELEASE_LOCK."
date = "2015-03-31"
lastmod = "2026-12-17"
tags = ["mysql"]
aliases = ["/eventos-y-bloqueo-exclusivo.html", "/posts/eventos-y-bloqueo-exclusivo/"]
+++

El programador de eventos de MySQL lanza cada ejecución a su hora, **sin comprobar si la anterior ha terminado**. Si un evento llama cada pocos segundos a un procedimiento almacenado que un día tarda más de lo previsto, las ejecuciones se empiezan a amontonar en la lista de procesos, compiten por los mismos datos y el problema se agrava solo. La solución es un bloqueo exclusivo con `GET_LOCK()` para garantizar que solo haya una ejecución a la vez.

## Reproducir el problema

Un evento que se ejecuta cada segundo y llama a un procedimiento que tarda cinco:

```sql
DELIMITER //
CREATE PROCEDURE sp_wait()
BEGIN
  SELECT SLEEP(5);
END //
DELIMITER ;

DROP EVENT IF EXISTS ev_wait;
CREATE EVENT ev_wait
  ON SCHEDULE EVERY 1 SECOND
  DO CALL sp_wait();
```

Con `SHOW PROCESSLIST;` verás varias ejecuciones simultáneas, unas cinco en este caso:

![SHOW PROCESSLIST con varias ejecuciones del evento solapadas](event_lock1.png)

Recuerda que el programador de eventos debe estar activo (`event_scheduler = ON`, el valor por defecto desde MySQL 8.0).

## La solución: GET_LOCK y RELEASE_LOCK

MySQL tiene [funciones de bloqueo con nombre](https://dev.mysql.com/doc/refman/8.0/en/locking-functions.html), que no bloquean ninguna tabla ni fila: solo reservan un nombre a nivel de servidor. `GET_LOCK(nombre, timeout)` devuelve `1` si consigue el bloqueo y `0` si otra sesión ya lo tiene y se agota el tiempo de espera. Con un *timeout* de `0`, no espera nada: si está ocupado, se rinde al momento.

```sql
DROP EVENT IF EXISTS ev_wait;
DELIMITER //
CREATE EVENT ev_wait
  ON SCHEDULE EVERY 1 SECOND
  DO
BEGIN
  IF GET_LOCK('test.sp_wait', 0) = 1 THEN
    CALL sp_wait();
    DO RELEASE_LOCK('test.sp_wait');
  END IF;
END //
DELIMITER ;
```

Si la ejecución anterior sigue en marcha, la nueva no consigue el bloqueo y termina sin hacer nada. Ahora la lista de procesos muestra una única ejecución:

![SHOW PROCESSLIST con una sola ejecución del evento gracias a GET_LOCK](event_lock2.png)

## Detalles a tener en cuenta

- **El nombre del bloqueo es global al servidor**, no a la base de datos. Usa un prefijo con el nombre del esquema (como `test.sp_wait`) para no chocar con otros procesos. El máximo son 64 caracteres.
- **El bloqueo se libera solo al cerrar la sesión.** Si el procedimiento falla antes de `RELEASE_LOCK()`, el bloqueo se libera igualmente al terminar la ejecución del evento, porque cada ejecución usa su propia conexión. Si usas esta técnica desde una aplicación con *pool* de conexiones, en cambio, asegúrate de liberarlo siempre.
- **Es local a cada servidor.** No coordina entre el origen y las réplicas ni entre nodos distintos; si el mismo proceso puede ejecutarse en varios servidores, necesitas otro mecanismo.
- Para ver quién tiene el bloqueo: `SELECT IS_USED_LOCK('test.sp_wait');` devuelve el identificador de la conexión que lo tiene, o `NULL` si está libre. En MySQL 8.0 también aparecen en `performance_schema.metadata_locks` con `OBJECT_TYPE = 'USER LEVEL LOCK'`.

Es un truco sencillo que evita un problema que normalmente solo aparece en producción, el día en que el procedimiento empieza a tardar más de lo habitual.
