# htmLawed RCE (CVE-2022-35914) + cron sobre script escribible → root (y la trampa de PrivateTmp)

> **Writeup sanitizado.** Flags redactadas. Metodología y razonamiento, sin regalar la sala.

**Tipo:** Linux · Easy
**Cadena:** `htmLawed 1.2.5 test (CVE-2022-35914) → RCE www-data → cron de root sobre script escribible → root`

---

## 1. Recon
- Dos puertos: **SSH (22)** y **HTTP (80)**.
- El 80 sirve la **página de test de htmLawed 1.2.5** (el fingerprint del escáner lo dice en el título). htmLawed es una librería de sanitización HTML en PHP; su *script de test* es justo lo vulnerable.

## 2. Foothold — CVE-2022-35914 (inyección de código PHP)
El script de test (`htmLawedTest.php`) acepta un parámetro `hhook` que acaba en un `call_user_func` — poniéndolo a `exec` y pasando el comando en `text`, hay RCE no autenticado. La petición necesita un `token` y un `sid` **frescos** (anti-CSRF): hay que hacer un GET de la página, extraerlos, y mandarlos en el POST.

> **Lección — adapta el PoC al despliegue, no al revés.** Los PoC públicos están escritos para **GLPI** (que incrusta htmLawed) y hardcodean la ruta `/vendor/htmlawed/htmlawed/htmLawedTest.php`. Aquí el test se servía **standalone**, así que esa ruta daba 404 y "todos los scripts fallaban". La corrección era de una línea: **apuntar el exploit a la ruta real** (`index.php`). Cuando un exploit conocido "no funciona", sospecha de la **ruta/endpoint** antes que del exploit.

> **Lección — confirma ejecución, no solo respuesta.** Con `text=id` devolviendo `uid=...` queda probado el RCE. De ahí, reverse shell (atención al egress) y upgrade de TTY.

## 3. Enumeración de privesc — un cron de root
Como `www-data`, lo estático (`sudo -l`, SUID, capabilities) no dio nada. Con **pspy** aparece un proceso recurrente: **root ejecuta un script de limpieza cada minuto** (un simple borrado de logs de Apache).

> **Lección — el vector no es lo que el script HACE, es quién puede ESCRIBIRLO.** `ls -la` del script: estaba **en propiedad de `www-data`** (mi usuario) con permisos de escritura. Es decir, poseo el fichero que ejecuta root. Patrón "yo escribo / root ejecuta". La clave fue **leer los permisos correctamente** (qué triada me aplica a *mí*, según dueño/grupo), no el contenido.

## 4. La trampa que enseña de verdad — PrivateTmp
Primer intento de privesc: que el cron copiara `bash` a `/tmp` y le pusiera SUID (`cp /bin/bash /tmp/rootbash; chmod 4755 ...`). **El fichero "nunca aparecía"** en `/tmp` desde mi shell, aunque el cron corría. No era *timing* ni `nosuid`.

> **Lección (la estrella) — `PrivateTmp` de systemd aísla `/tmp` por servicio.** El servicio web corría con `PrivateTmp=yes`, lo que le da un **`/tmp` y `/var/tmp` privados** (un *mount namespace* propio). Mi shell, al ser hija del servicio web, veía ese `/tmp` sandbox; el **cron de root**, en el namespace global, creaba el `rootbash` en el **`/tmp` real** — dos ficheros distintos bajo el mismo nombre. Por eso una **reverse shell sí funcionó** (la red no depende del namespace de ficheros) y el fichero SUID no se veía.
>
> **Cómo se hace bien:** escribir el payload en una ruta **compartida** (el propio webroot, `/home`, `/opt`), nunca en `/tmp`/`/var/tmp` cuando hay un servicio con PrivateTmp. Con el SUID bash en ruta compartida, `./rootbash -p` da `euid=0`. Diagnóstico: `systemctl show <servicio> -p PrivateTmp`.

## Qué me llevo
- **Exploit conocido que "falla" → revisa la RUTA/endpoint** (PoC de GLPI vs app standalone: cambiar la URI a `index.php`).
- **CVE-2022-35914:** `hhook=exec` + `text`, con `token`/`sid` frescos.
- **Privesc por cron + fichero escribible:** `ls -la` del script y su dir; **lee bien los permisos** (qué triada te aplica a ti).
- **PrivateTmp:** si dejas un fichero por un cron de root y no lo ves desde tu shell de servicio, es el `/tmp` privado del servicio → **payload en ruta compartida** o **reverse de red**. `/tmp` y `/var/tmp` pueden mentirte; una conexión de red no.

<sub>⚠️ Contenido educativo sobre un laboratorio autorizado. Flags redactadas.</sub>
