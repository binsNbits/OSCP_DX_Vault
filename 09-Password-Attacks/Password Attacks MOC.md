---
tags: [password, methodology]
---
# Password Attacks MOC

> Credentials are the connective tissue of every box and network. This section: cracking hashes offline,
> spraying/brute-forcing online, and the reuse discipline that finds more than any exploit.
> Related: [[Hash Cracking]] · [[Online Brute Force]] · [[The Enumeration Mindset]] · [[AD MOC]]

## The reuse doctrine (read this first, it matters most)
A credential is never "one credential" — it is a **key you must try in every lock**. When you obtain any
username or password/hash:
- Try it on **every service** on the box (SSH, SMB, WinRM, RDP, web, DB, FTP).
- Try it as **other users'** password (people reuse; boxes model it).
- Try it on **every other host** in the network (local-admin hash reuse is rampant in AD). → [[Credential Access and Movement]]
- Keep a running `creds.txt`: `user : secret : source : works-on`.

This single habit finds more footholds and privescs than any CVE. → [[The Enumeration Mindset]]

## Two families of attack
```
OFFLINE (you have the hash)  →  crack it → [[Hash Cracking]]   (unlimited attempts, no lockout, fast)
ONLINE  (you have a login)   →  spray/brute → [[Online Brute Force]]   (slow, lockout risk — be surgical)
```
Prefer offline whenever you can get the hash. And prefer **using a hash directly** (pass-the-hash) over cracking
it at all. → [[Credential Access and Movement]]

## Where credentials come from (the sources)
- Config files, `.env`, `web.config`, `wp-config.php`, connection strings. → [[Credential Hunting Windows]] / [[Linux Enumeration]]
- Databases (dump the users table). → [[SQL Injection]] · [[3306 - MySQL]]
- Service enumeration: SNMP process args, LDAP descriptions, SMB shares, SMTP user-enum. → [[161 - SNMP]] · [[389 - LDAP]]
- History files, memory (LSASS), SAM/NTDS. → [[Credential Access and Movement]]
- Kerberos: AS-REP / Kerberoast hashes. → [[Kerberos Attacks]]
- SSH keys (crack the passphrase). → [[22 - SSH]]

## Building targeted wordlists (beats rockyou for custom passwords)
Generic rockyou fails on box-specific passwords. Generate targeted lists:
```bash
cewl -d 2 -m 5 -w cewl.txt http://box.htb           # scrape words FROM the target site
hashcat --stdout cewl.txt -r /usr/share/hashcat/rules/best64.rule > mutated.txt   # mutate them
# username-based guesses, seasonal patterns (Spring2024!, Company123!):
```
→ [[Wordlists]]

## Password policy first (before any online attack)
Check lockout/complexity so you don't lock accounts (critical on the exam):
```bash
crackmapexec smb <dc> -u user -p pass --pass-pol
rpcclient -U "" -N <dc> -c getdompwinfo
```
→ [[135-139-445 - SMB]] · [[Online Brute Force]]

## Sub-notes
- [[Hash Cracking]] — identify + crack with hashcat/john, modes, rules, JWTs, keys, KeePass.
- [[Online Brute Force]] — hydra/cme/kerbrute, spraying, when it's worth it.

## Pitfalls  #rabbit-hole
- Grinding online brute force when the intended path is a credential already sitting in a config file.
- Cracking a hash you could pass-the-hash. → [[Credential Access and Movement]]
- Not reusing a found credential everywhere — the #1 missed win.
- Locking out domain accounts by spraying without checking the policy.
