---
tags: [methodology]
---
# Foothold MOC

> The bridge between "I found a bug" and "I have a stable shell as a low-priv user."
> Related: [[Methodology Overview]] · [[Web MOC]] · [[Linux PrivEsc MOC]] · [[Windows PrivEsc MOC]]

## The four steps of gaining a foothold

```
1. Turn a vuln into code execution or credentials
2. Deliver a payload → catch a shell            → [[Reverse and Bind Shells]]
3. STABILISE the shell (PTY, don't lose it)     → [[Shell Upgrade and TTY]]
4. Move tools/files on & off the box            → [[File Transfers]]
```

## Where footholds come from (rough frequency on HTB/OSCP)
1. **Web app bug** → webshell / reverse shell. → [[Web MOC]]
2. **Known service CVE** for an exact version. → [[Public Exploit Research]]
3. **Default / found / reused credentials** into SSH/SMB/WinRM/RDP/DB. → [[Password Attacks MOC]]
4. **Anonymous access** leaking source/creds (FTP/SMB/NFS/LDAP/SNMP). → [[Service Enumeration Methodology]]
5. **AD-specific** (AS-REP/Kerberoast → crack → WinRM). → [[AD MOC]]

## The two universal outputs of enumeration
Everything you find reduces to one of these — know what to do with each:
- **Code execution** (RCE, webshell, injection) → catch a reverse shell (or a **bind** shell if the target's
  outbound is firewalled), then stabilise & privesc. → [[Reverse and Bind Shells]]
- **Credentials** (plaintext/hash/key) → log into a service, then reuse them everywhere. → [[Password Attacks MOC]]

## First 60 seconds after landing a shell
Before anything else, do these so you don't lose progress and can work efficiently:
1. **Stabilise** the TTY (`python3 pty` trick). → [[Shell Upgrade and TTY]]
2. `id` / `whoami` + `hostname` + `ip a` → know who and where you are (and screenshot for the report).
3. Start local enumeration. → [[Linux PrivEsc MOC]] / [[Windows PrivEsc MOC]]
4. Grab the user flag if present, note its location.

## Key supporting notes
- [[Reverse and Bind Shells]] — the payloads and the listener
- [[Shell Upgrade and TTY]] — a usable interactive shell
- [[File Transfers]] — getting tools onto the box (and loot off)
- [[Public Exploit Research]] — finding, vetting, and fixing public exploits
- [[Reverse Shell Cheatsheet]] — copy-paste payloads by language/platform
