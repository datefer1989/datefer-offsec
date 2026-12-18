# 🛠️ Tools

Herramientas pequeñas, en un solo fichero y sin dependencias, que me escribo para ir más rápido en enumeración. Filosofía: **triar, no sustituir** — no pretenden reemplazar a LinPEAS/GTFOBins, sino decirme *dónde mirar primero* con cero ruido y entendiendo cada línea de lo que ejecuto.

| Herramienta | Qué hace |
|---|---|
| [`suid-triage.sh`](./suid-triage.sh) | Clasifica los binarios SUID de la máquina en 3 cubos para privesc, con el **comando exacto** de GTFOBins (308 binarios, offline) |

---

## `suid-triage.sh`

El problema nunca es *sacar* los SUID (`find / -perm -4000`), es **saber cuál de los que salen es el bueno** sin ir uno a uno a GTFOBins. Este script coge esa lista y la reparte:

- `[!]` **EXPLOTABLE CONOCIDO** — está en GTFOBins. Imprime el **comando exacto** de la técnica SUID + el link a su página. Empieza por aquí.
- `[?]` **NO ESTÁNDAR** — no es un SUID del sistema base **ni** está en GTFOBins → **investiga su versión** (`searchsploit`, `--help`, `strings`). Aquí caen los binarios *custom* con nombre propio, que **suelen ser el vector diseñado de la caja**.
- `[.]` **Normal del sistema** — `su`, `sudo`, `ping`, `mount`… ignóralos. (Avisa aparte si `pkexec` está presente → posible **PwnKit CVE-2021-4034**.)

La base de datos de comandos (308 binarios con función `suid`) viene de **GTFOBins**, embebida en el propio script (base64) → **funciona offline**, sin internet ni dependencias.

### Uso
```bash
./suid-triage.sh                                          # busca en /
./suid-triage.sh /var                                     # acota la búsqueda
./suid-triage.sh -n /                                     # sin colores (para redirigir a fichero)
find / -perm -4000 -type f 2>/dev/null | ./suid-triage.sh -   # lee la lista de stdin
```
Bash puro, corre en cualquier víctima Linux (no necesita python). Transfiérelo como cualquier otro (`wget`/`curl` desde tu http.server, o pégalo).

### Por qué existe (y sus límites)
LinPEAS hace esto y mucho más, pero **entierra el dato entre miles de líneas**. Para el triaje de SUID en concreto, prefiero una salida corta que entiendo entera y que me da el comando listo para pegar. No cubre capabilities, cron, ni kernel exploits — para eso, LinPEAS o la metodología completa del repo. Es una navaja, no un taller.

<sub>⚠️ Úsalo solo en sistemas donde tengas autorización (laboratorios, CTFs, pentests contratados).</sub>
