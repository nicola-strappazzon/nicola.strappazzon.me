+++
title = 'SSHd'
weight = 1
+++

Para asegurar el servidor SSH contemplar como mínimo lo siguiente:

```bash
sudo vim /etc/ssh/sshd_config.d/10-hardening.conf
```

Incluye la siguiente configuración:

```
PermitRootLogin no
AuthenticationMethods publickey
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
AllowUsers nicola
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
AuthorizedKeysFile .ssh/authorized_keys
```

Verificamos y reiniciamos:

```bash
sudo sshd -t && sudo systemctl reload ssh
```

El comando `sshd -t` comprueba la sintaxis, si hay un error lo muestra y no se recarga nada, así no te quedas fuera. Y el `reload` aplica la nueva configuración sin cortar las sesiones abiertas. Con eso basta para los cambios del sshd_config.
