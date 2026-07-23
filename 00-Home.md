# 00 - Home (Master MOC)

> The single map of content for the whole vault. Everything is one or two hops from here.
> Start here every session.

## The loop you are training

```
        ┌─────────────────────────────────────────────────────────┐
        │                                                         │
        ▼                                                         │
   ENUMERATE ──► IDENTIFY ──► RESEARCH ──► EXPLOIT ──► FOOTHOLD ──►│
   (find        (what is     (how is it   (get        (stabilise  │
    attack       this? ver?)  attacked?)   code exec)  the shell) │
    surface)                                                       │
        ▲                                                          ▼
        │                                              ENUMERATE (local)
        │                                                          │
        └──────────────── PRIVESC ◄──── RESEARCH ◄─────────────────┘
                            │
                            ▼
                    LOOT ──► PIVOT (repeat on next host)
```

The whole game is **[[Methodology Overview|enumerate → identify → research → exploit]]**, repeated at two
scales: once to get onto the box (foothold) and again to become root/SYSTEM (privesc), then again per host if
there is a network ([[Pivoting MOC]], [[AD MOC]]).

## 1. Mindset & process

- [[Methodology Overview]] — the master procedure, top to bottom
- [[The Enumeration Mindset]] — why "enumerate harder" is the whole exam
- [[Note-Taking and Reporting]] — how to document (Obsidian + Anki + report)
- [[Time Management and Exam Strategy]] — the 24-hour clock, point budgeting, when to walk away

## 2. Enumeration (recon)

- [[Enumeration MOC]] — start of every box
- [[Nmap Deep Dive]] — the one tool you must know cold
- [[Service Enumeration Methodology]] — the per-port decision tree
- **Per-port notes:** [[21 - FTP]] · [[22 - SSH]] · [[23 - Telnet]] · [[25 - SMTP]] · [[53 - DNS]] · [[69 - TFTP]]
  · [[79 - Finger]] · [[80-443 - HTTP and HTTPS]] · [[88 - Kerberos]] · [[110-143 - POP3 and IMAP]]
  · [[111 - RPCbind and NFS]] · [[135-139-445 - SMB]] · [[161 - SNMP]] · [[389 - LDAP]] · [[512-513-514 - R-services]]
  · [[623 - IPMI]] · [[873 - rsync]] · [[1099 - Java RMI]] · [[1433 - MSSQL]] · [[1521 - Oracle TNS]]
  · [[2375 - Docker API]] · [[3306 - MySQL]] · [[3389 - RDP]] · [[5432 - PostgreSQL]] · [[5900 - VNC]]
  · [[5985 - WinRM]] · [[6379 - Redis]] · [[6667 - IRC]] · [[8009 - AJP]] · [[9200 - Elasticsearch]]
  · [[11211 - Memcached]] · [[27017 - MongoDB]]

## 3. Web (usually where the foothold is)

- [[Web MOC]] — attack surface map for port 80/443
- Content discovery: [[Web Content Discovery]] · [[Virtual Hosts and Subdomains]] · [[CMS Enumeration]]
- Injection: [[SQL Injection]] · [[Command Injection]] · [[Server-Side Template Injection]] · [[XXE]]
- Files: [[Local and Remote File Inclusion]] · [[File Upload Attacks]]
- Logic/auth: [[Authentication Attacks]] · [[Insecure Deserialization]] · [[Cross-Site Scripting]]

## 4. Foothold — turning a bug into a shell

- [[Foothold MOC]]
- [[Reverse and Bind Shells]] · [[Shell Upgrade and TTY]] · [[File Transfers]] · [[Public Exploit Research]]

## 5. Privilege escalation

- [[Linux PrivEsc MOC]] — SUID, sudo, cron, kernel, PATH, capabilities
- [[Windows PrivEsc MOC]] — services, tokens, registry, credential hunting

## 6. Networks: Active Directory & pivoting

- [[AD MOC]] — enumeration, Kerberos, movement, domain dominance
- [[Pivoting MOC]] — tunneling to reach the next subnet

## 7. Cross-cutting skills

- [[Password Attacks MOC]] — cracking hashes, spraying, brute forcing
- [[Tool Cheatsheets]] · [[Reverse Shell Cheatsheet]] · [[Wordlists]]

## Tags to browse by

`#service` `#web` `#privesc-linux` `#privesc-windows` `#ad` `#pivot` `#password` `#tool` `#oscp-tip`
`#rabbit-hole` (things that waste time — read these to avoid them)
