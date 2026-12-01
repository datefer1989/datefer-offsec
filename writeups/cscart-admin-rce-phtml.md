# CS-Cart default creds → authenticated RCE (.phtml) → password reuse + sudo ALL → root

> **Writeup sanitizado y orientado a técnica.** Sin flags, credenciales, hosts ni nombre de máquina.

**Tipo:** Linux · Fundamental
**Cadena:** `[callejón: CVE de correo sin usuarios] → pivote a web → CS-Cart /admin (default creds) → authenticated RCE (.php→.phtml) → password reuse → sudo ALL → root`

---

## 1. Recon
Máquina antigua: web PHP (CS-Cart) en el 80, servicios de correo (POP3/IMAP, Dovecot) y Samba. Sin SMTP (25) ni RPC accesible.

## 2. El callejón (y la lección)
Me fijé en un CVE de los servicios de correo cuyo PoC pedía un **usuario** (email disclosure). Para enumerar usuarios pensé en `smtp-user-enum -M VRFY`… pero:

> **Lección — no tuneles en un vector; comprueba que la herramienta encaja con lo que hay abierto.** `VRFY` es un verbo **SMTP (puerto 25)**, y el 25 estaba **cerrado** (el correo era POP3/IMAP). Sin SMTP y **sin RPC/SMB** del que sacar usuarios, no había lista posible → el vector estaba muerto. Cuando la fuente de datos que necesita un exploit no existe en el objetivo, **vuelve a lo que sí tienes** en vez de forzarlo.

## 3. Foothold — pivote a la web
```bash
ffuf -u http://TARGET/FUZZ -w <wordlist>     # -> /admin
```
> **Lección — producto con nombre → `/admin` + default creds + searchsploit.** El panel era **CS-Cart** (un producto conocido), no una app a medida. `admin:admin` entró, y `searchsploit cs-cart` dio un **authenticated RCE** (EDB 48891).

> **Lección — subida de PHP filtrada → `.phtml`.** El exploit sube una webshell por el *template/file manager editor*, pero `.php` está filtrado. Apache ejecuta igualmente **`.phtml`** (y `.php5`/`.php4`/`.phar`/`.pht`) → renombras la shell, la visitas en su ruta pública y tienes ejecución. Clásico bypass de blacklist de extensiones.

## 4. Privesc — reuso + sudo ALL
> **Lección — lo barato primero.** Había un usuario local visible; probé la **misma contraseña** (reuso) → `su <user>`. Luego:
> ```bash
> sudo -l        # (ALL) ALL
> sudo su        # root
> ```
> `sudo -l` siempre lo primero: aquí era `(ALL) ALL`, root inmediato.

## Qué me llevo
- **No fuerces un vector:** si un exploit necesita datos (p.ej. usuarios) que el objetivo no expone (sin SMTP/25, sin RPC), es un callejón → vuelve a la web.
- **Panel con nombre → `/admin` (ffuf) + default creds (`admin:admin`) + searchsploit** → authenticated RCE.
- **`.php` filtrado → `.phtml`** (y variantes) para saltar la blacklist de subida.
- **Privesc trivial por reuso de contraseña + `sudo -l` = `(ALL) ALL`.** Siempre `sudo -l` primero.

<sub>⚠️ Contenido educativo sobre un laboratorio autorizado. Flags y credenciales redactadas.</sub>
