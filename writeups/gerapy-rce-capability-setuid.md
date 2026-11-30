# Gerapy default creds → CVE-2021-43857 → capability `cap_setuid` → root

> **Writeup sanitizado y orientado a técnica.** Sin flags, credenciales, hosts ni nombre de máquina.

**Tipo:** Linux · Fundamental
**Cadena:** `Gerapy (default creds) → RCE autenticado (CVE-2021-43857) → cuenta de servicio → capability cap_setuid en python → root`

---

## 1. Recon
SSH + una web Python (WSGI) en un puerto alto → **Gerapy** (panel de gestión de Scrapy).

## 2. Foothold — default creds + RCE autenticado
- El panel pide login → **credenciales por defecto `admin:admin`** (primer disparo ante cualquier panel con nombre).
- `searchsploit gerapy` → **RCE autenticado**.

> **Lección — cuando el primer PoC no arranca, no te empeñes: busca otro.** El exploit de ExploitDB fallaba sin arreglo trivial. Un PoC alternativo (CVE-2021-43857) con parámetros limpios (`-t target -p port -L lhost -P lport`) dio la reverse al momento. Un exploit roto no cierra el vector; cambia de implementación antes de pelearte con dependencias.

Shell como **cuenta de servicio** (uid 1000).

## 3. Privesc — capability, no SUID
Como cuenta de servicio, lo barato primero: SUID (nada), credenciales (nada útil), cron… y aquí es donde se pierde tiempo.

> **Lección — rabbit holes que descartar rápido.** Una `db.sqlite3` de la app, el scheduler interno de la propia aplicación, un `run.sh` que arranca el server… parecen vectores pero no lo son. El patrón "algo que corre solo" invita a perseguir cron/pspy; aquí no iba por ahí.

> **Lección clave — `getcap` que vuelve vacío es sospechoso: relánzalo con ruta absoluta.** En una cuenta de servicio, `getcap` **no suele estar en el `$PATH`** → se ejecuta y no devuelve nada (o "command not found" silencioso), y concluyes "no hay capabilities" por error. Con ruta absoluta aparece:
> ```bash
> /usr/sbin/getcap -r / 2>/dev/null
> ```

> **Lección — leer la salida de `getcap`.** Salían varias `cap_net_raw=ep` (en `ping`, `mtr-packet` — **benignas, ruido del sistema**) y, escondida entre ellas, **`cap_setuid=ep` en un intérprete Python**. La habilidad es **tachar las `cap_net_*` y cazar la `cap_setuid`/`cap_dac_*`/`cap_sys_*`**.

> **Lección — qué significa `=ep`.** Una capability de fichero vive en 3 conjuntos: **Permitted** (disponible), **Effective** (activa ya, sin levantarla por código) e **Inheritable**. `=ep` = Permitted+Effective → ese `e` la hace explotable en el acto. `cap_setuid` sobre un intérprete = ponerte uid 0 sin ser SUID:
> ```bash
> python3 -c 'import os; os.setuid(0); os.execl("/bin/sh","sh")'
> ```
> → **root**.

## Qué me llevo
- **Panel con nombre → default creds primero** (`admin:admin`), luego `searchsploit <producto>`.
- **Primer PoC roto ≠ vector cerrado:** prueba otra implementación antes de pelearte con dependencias.
- **Privesc por capability, no solo SUID:** si la enum de SUID da vacío, `getcap` es la siguiente parada — **con ruta absoluta**, porque no está en el PATH de las cuentas de servicio.
- **Leer caps:** descarta `cap_net_*` (benignas), caza `cap_setuid`/`cap_dac_*`/`cap_sys_*`. `=ep` = effective+permitted = explotable directo.

<sub>⚠️ Contenido educativo sobre un laboratorio autorizado. Flags y credenciales redactadas.</sub>
