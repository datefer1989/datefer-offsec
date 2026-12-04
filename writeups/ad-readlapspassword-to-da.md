# AD: enum anónima → credencial en `description` → ReadLAPSPassword → Domain Admin

> **Writeup sanitizado y orientado a técnica.** Sin flags, credenciales, hosts ni nombre de máquina.

**Tipo:** Windows · Active Directory (standalone) · Fundamental
**Cadena:** `LDAP anonymous bind → lista de usuarios → pass en campo description → BloodHound → ReadLAPSPassword sobre el DC → LAPS → Domain Admin`

---

## 1. Enumeración anónima
Superficie clásica de un DC (Kerberos, LDAP, SMB, WinRM). SMB permite **Null Auth** y **LDAP acepta anonymous bind**.

> **Lección — de "sin credenciales" a una lista de usuarios.** Con bind anónimo, `nxc ldap/smb --rid-brute` (o `--users`) devuelve los `sAMAccountName` del dominio. El **base DN** se construye del dominio: `ejemplo.local` → `dc=ejemplo,dc=local` (cada etiqueta separada por punto es un `dc=`).

## 2. La credencial estaba a la vista
> **Lección — en AD, revisa SIEMPRE el campo `description` de los usuarios.** Los administradores dejan ahí contraseñas con una frecuencia vergonzosa. El volcado LDAP (o `nxc ldap --users`) muestra la `description` de cada cuenta; una de ellas traía la contraseña en claro → usuario de dominio válido. (AS-REP roasting no dio nada: ningún usuario sin preauth.)

## 3. Con un usuario válido: BloodHound
> **Lección — user válido = arranca el flujo de AD, no te quedes mirando.** Recolecta con `bloodhound-python -c all`, sube el zip, y busca el **OUTBOUND Object Control** de tu usuario / el *Shortest Path to Domain Admins*. No se adivina el siguiente salto: el grafo te lo enseña.

El grafo marcó que el usuario tenía **`ReadLAPSPassword`** sobre el Domain Controller.

## 4. LAPS → Domain Admin
> **Lección — `ReadLAPSPassword` = leer la contraseña del `Administrator` local de esa máquina.** LAPS guarda esa pass en el atributo `ms-MCS-AdmPwd` del objeto-equipo. Con el permiso, `nxc ldap -M laps` la revela.

> **Lección clave — LAPS sobre un DC = Domain Admin, y el matiz del `--local-auth`.** El usuario a usar es **siempre `Administrator`** (LAPS gestiona esa cuenta). En una **máquina miembro** sería el Administrator *local* → se autentica con `--local-auth`. Pero un **DC no tiene SAM local**: su `Administrator` ES el **Administrator del dominio** → se autentica **sin `--local-auth`** y eres Domain Admin directamente:
> ```bash
> nxc ldap <DC> -u USER -p 'PASS' -M laps            # -> Administrator : <LAPS_pass>
> evil-winrm -i <DC> -u Administrator -p '<LAPS_pass>'   # sin --local-auth -> DA
> ```
> Contraseñas de LAPS suelen llevar `# ; % &` → **comillas simples siempre**.

## Qué me llevo
- **Bind anónimo LDAP / Null SMB → lista de usuarios** (`--rid-brute`/`--users`); base DN = el dominio en `dc=`.
- **Campo `description` de usuarios = passwords.** Parada obligatoria en toda enum AD.
- **User válido → BloodHound → outbound object control**; el grafo marca el camino.
- **`ReadLAPSPassword` → `-M laps`** = pass del `Administrator`.
- **LAPS en un DC = Domain Admin** (su Administrator es el del dominio) → **sin `--local-auth`**; en máquina miembro, con `--local-auth`.

<sub>⚠️ Contenido educativo sobre un laboratorio autorizado. Flags y credenciales redactadas.</sub>
