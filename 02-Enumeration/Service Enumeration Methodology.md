---
tags: [methodology]
---
# Service Enumeration Methodology

> The generic decision tree you apply to *any* open port, then the port-specific note fills in the details.
> Related: [[Enumeration MOC]] · [[The Enumeration Mindset]]

## The universal per-service questions

For **every** open port, answer these in order. They apply whether it's an obscure custom service or plain SSH:

1. **What is it, exactly?** Product + version. (`-sV`, banner grab, HTTP headers, login-page footer.)
2. **Can I talk to it anonymously?** Null session / anonymous login / unauthenticated API. Huge number of
   footholds are just "the service let me in without creds."
3. **Does it have default / weak credentials?** Every admin panel, DB, and appliance ships with defaults.
4. **What does it leak?** Usernames, hostnames, file paths, other hosts, internal IPs, version strings.
   → [[The Enumeration Mindset]]
5. **Is this exact version vulnerable?** `searchsploit`, Google `<product> <version> exploit/CVE`.
   → [[Public Exploit Research]]
6. **Is it misconfigured?** World-readable share, writable directory, dangerous feature left on.
7. **Can I reuse creds here** that I found elsewhere? → [[Password Attacks MOC]]

If you can answer all seven for every port, you are not stuck — you have a ranked lead list.

## The generic banner grab (when nmap won't ID it)

```bash
nc -nv $IP <port>          # connect and read what it says; hit Enter, type HELP
ncat --ssl $IP <port>      # if it's TLS-wrapped
curl -v telnet://$IP:<port>
openssl s_client -connect $IP:<port>   # TLS services — also dumps the cert (hostnames!)
```
Read the banner *carefully*. It often names the product and version outright.

## Anonymous / null access — always try it first

The cheapest possible win. One command per service:
| Service | Anonymous check |
|---|---|
| FTP | `ftp $IP` → `anonymous` / blank → [[21 - FTP]] |
| SMB | `smbclient -L //$IP/ -N` → [[135-139-445 - SMB]] |
| NFS | `showmount -e $IP` → [[111 - RPCbind and NFS]] |
| LDAP | `ldapsearch -x -H ldap://$IP -s base` → [[389 - LDAP]] |
| RPC | `rpcclient -U "" -N $IP` → [[135-139-445 - SMB]] |
| SNMP | `snmpwalk -v2c -c public $IP` → [[161 - SNMP]] |
| Redis | `redis-cli -h $IP` → [[6379 - Redis]] |
| MongoDB | `mongosh mongodb://$IP` (no auth by default) → [[27017 - MongoDB]] |
| SMTP | `VRFY`/`EXPN` user enum → [[25 - SMTP]] |
| rsync | `rsync --list-only rsync://$IP/` → [[873 - rsync]] |
| Memcached | `nc $IP 11211` → `stats` → [[11211 - Memcached]] |
| Finger | `finger @$IP` (user enum) → [[79 - Finger]] |
| Docker API | `curl http://$IP:2375/version` → [[2375 - Docker API]] |
| R-services | `rlogin -l root $IP` (host trust) → [[512-513-514 - R-services]] |
| Printer (9100) | `nc $IP 9100` → `@PJL INFO ID` / PRET `ls` → [[9100-515-631 - Printers]] |

## Default-credential reflex

For any admin panel / appliance / DB, before anything clever, try:
- `admin:admin`, `admin:password`, `admin:<blank>`, `root:root`, `sa:` (MSSQL), `postgres:postgres`,
  `tomcat:tomcat`, product-specific defaults (Google "`<product>` default credentials").
- Check `/usr/share/seclists/Passwords/Default-Credentials/` for curated lists.

## Version → exploit pipeline

Once you have `product version`:
```bash
searchsploit <product> <version>
searchsploit -m <id>          # copy an exploit locally to read & edit
```
Then Google the same string plus `exploit`, `CVE`, `github poc`. **Read the exploit before running it.**
→ [[Public Exploit Research]]

## Priority order when everything is open

If a box has many services, work them in rough value order (highest chance of foothold first):
1. **Web (80/443/8080/…)** — the most common foothold on modern boxes. → [[Web MOC]]
2. **SMB (445)** — shares, null sessions, RCE CVEs, cred reuse. → [[135-139-445 - SMB]]
3. **FTP/NFS** — anonymous file access, source-code leaks.
4. **SNMP (UDP 161)** — leaks tons: processes, users, sometimes creds. → [[161 - SNMP]]
5. **Databases (MSSQL/MySQL/Postgres/Redis/Mongo)** — default creds → RCE / file read.
6. **SSH/RDP/WinRM** — rarely the *entry* (need creds first) but the payoff of cred reuse.

But this is a *default* order — the actual order is set by what your enumeration reveals is interesting.
