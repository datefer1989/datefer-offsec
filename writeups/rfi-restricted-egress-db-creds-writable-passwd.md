# RFI (galería PHP) + egress filtrado + creds en DB (doble base64) → /etc/passwd escribible → UID 0

> **Writeup sanitizado.** Flags y credenciales redactadas. Metodología y razonamiento, sin regalar la sala.

**Tipo:** Linux · Intermediate
**Cadena:** `galería PHP vulnerable (RFI) → reverse por puerto de servicio permitido → creds MySQL en config del webroot → tabla users (doble base64) → SSH lateral → /etc/passwd escribible → UID 0`

---

## 1. Recon
- Superficie: **FTP (21), SSH (22), HTTP (80), RPC (111), SMB (139/445), MySQL (3306/33060)**.
- El 80 sirve una **galería de fotos en PHP** (versión antigua, vulnerable). FTP anónimo acepta login pero el canal de datos no responde sobre la VPN → rabbit hole, lo dejo.

> **Lección — no tuneles un vector muerto.** El FTP anónimo "entra" pero el listado se cuelga (canal de datos filtrado sobre VPN). En vez de pelearme con `passive`/`active`, lo abandoné y seguí con el 80. El tiempo perdido en un vector que no responde no vuelve.

## 2. Foothold — RFI en la galería
La galería expone un parámetro de inclusión (`image.php?img=` / `?i=`). Primera comprobación siempre: **RFI** — apuntar la inclusión a un servidor propio. El objetivo descarga el fichero (`GET /rev.php 200` en mi servidor) → la inclusión remota funciona.

> **Lección — RFI se prueba primero (test de 5s).** Si tu servidor recibe la petición **y el código se ejecuta**, es RCE directo. Para distinguir "se ejecuta" de "solo lo lee", sirve un webshell de comando (`<?php system($_GET['c']); ?>`) y dispara con `&c=id`: si vuelve `uid=...`, hay ejecución; si no, la inclusión es solo lectura y toca pivotar.

> **Lección (la gorda) — egress filtrado: la reverse no vuelve por los puertos típicos.** El fetch por el 80 funcionaba, pero la reverse **no volvía ni por 4444 ni por 443**. No era el exploit: era un firewall de salida. La reverse acabó volviendo por el **21** (uno de los puertos de servicio abiertos del propio objetivo). **Regla: si el fetch va pero la reverse no vuelve, prueba a que la reverse salga por los puertos de servicios ABIERTOS del target (21/80/443…), no solo por los de siempre.**

## 3. Lateral — credenciales en la config del webroot → MySQL
Con shell de `www-data`, el fichero de conexión de la app en el webroot (`db.php`) contiene las **credenciales de MySQL en claro** (patrón universal: `config.php`/`db.php`/`wp-config.php` siempre las llevan).

Dentro de MySQL, la tabla `users` de la app guarda las contraseñas de **usuarios reales del sistema**, pero **codificadas en doble base64** (no en claro ni hasheadas).

> **Lección — MySQL es un vector, no un adorno.** Las creds de la DB abren la tabla de usuarios, y esas credenciales se **reutilizan para el sistema** (SSH/`su`). Y si al decodificar base64 el resultado **sigue teniendo pinta de base64** (solo alfanumérico, acaba en `=`), **vuelve a decodificar** — aquí había dos capas. Una vez decodificado: SSH como usuario del sistema.

> **Lección — `su` exige una PTY.** Antes de estabilizar la shell, `su <user>` pedía la contraseña y se colgaba (no por credencial mala, sino por falta de terminal de control). Upgrade a TTY (`python -c 'import pty; pty.spawn("/bin/bash")'`) **o** SSH directo → resuelto.

## 4. Privesc — /etc/passwd escribible → UID 0
Barrido de privesc: `sudo -l`, SUID, capabilities y cron sin resultado. El vector estaba en el **punto de ficheros sensibles escribibles**: `/etc/passwd` tenía permiso de escritura para mi usuario.

> **Lección — `/etc/passwd` escribible = root en 3 pasos.** (1) `openssl passwd <pass>` genera un hash; (2) se añade una línea con ese hash y **UID 0 / GID 0** (`echo 'nuevo:$1$...:0:0:root:/root:/bin/bash' >> /etc/passwd`) — **comillas simples** para que bash no expanda los `$` del hash, y **`>>`** nunca `>`; (3) `su nuevo` → `id` = `uid=0`. El `0:0` es lo que da root, no el nombre.

## Qué me llevo
- **Enumeración web primero, y no tunelar vectores muertos** (el FTP sobre VPN era una trampa de tiempo).
- **RFI → confirma EJECUCIÓN** (webshell de comando) antes de asumir que el exploit "falla".
- **Egress filtrado:** si la reverse no vuelve, el problema casi nunca es el exploit → **reverse por un puerto de servicio abierto del target**.
- **DB como pivote:** config del webroot → creds MySQL → tabla de usuarios → **ojo a codificaciones en capas (doble base64)** → reutilización para SSH.
- **`su` necesita PTY** (o SSH directo).
- **Privesc por `/etc/passwd` escribible:** hash de `openssl` **dentro** de la línea, comillas simples, `>>`, UID 0.

<sub>⚠️ Contenido educativo sobre un laboratorio autorizado. Flags y credenciales redactadas.</sub>
