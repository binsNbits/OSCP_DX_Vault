---
tags: [service, ad]
---
# 389 - LDAP (also 636 LDAPS, 3268 Global Catalog)

> Lightweight Directory Access Protocol — the database behind Active Directory. Often queryable anonymously,
> dumping users, groups, and sometimes passwords in description fields.
> Related: [[135-139-445 - SMB]] · [[88 - Kerberos]] · [[AD MOC]] · [[Password Attacks MOC]]

## What it is
A hierarchical directory. In AD, LDAP *is* the domain database: every user, group, computer, and their
attributes. Port 389 (LDAP), 636 (LDAPS/TLS), 3268/3269 (Global Catalog — forest-wide). If you can read it,
you can map the whole domain.

## Anonymous bind — try first
```bash
# Find the naming context (base DN) without knowing the domain:
ldapsearch -x -H ldap://$IP -s base namingcontexts
# Then dump everything under it:
ldapsearch -x -H ldap://$IP -b "DC=box,DC=htb"
# Just users:
ldapsearch -x -H ldap://$IP -b "DC=box,DC=htb" "(objectClass=person)" sAMAccountName description
```
`-x` = simple auth (anonymous). If anonymous bind is allowed you get a full dump.

## What to harvest
- **`sAMAccountName`** → the user list. → [[Password Attacks MOC]]
- **`description` / `info` / `comment` fields** → admins *love* to write passwords here. Grep for "pass".
- **Group memberships** → who's in `Domain Admins`, service accounts, etc.
- **`userPrincipalName`, `mail`** → email/username formats.
- **`servicePrincipalName` (SPN)** → Kerberoastable service accounts. → [[Kerberos Attacks]]
- **Computer objects** → other hosts to pivot to. → [[Pivoting MOC]]

## Authenticated (once you have any domain cred)
```bash
ldapsearch -x -H ldap://$IP -D 'user@box.htb' -w 'password' -b "DC=box,DC=htb"
```
Better: use AD-aware tooling that parses LDAP for you:
```bash
# BloodHound data collection (the standard for AD attack pathing):
bloodhound-python -u user -p pass -d box.htb -ns $IP -c all
# Nice CLI enum:
nxc ldap $IP -u user -p pass --users --groups
windapsearch -d box.htb --dc-ip $IP -u user@box.htb -p pass -U   # users
ldapdomaindump -u 'box.htb\user' -p pass $IP                      # HTML dump of the whole directory
```
Then load into **BloodHound** to *see* the shortest path to Domain Admin. → [[AD MOC]]

## Cheap wins
- **Passwords in `description`** — unauthenticated, a genuine foothold on many boxes.
- **AS-REP roastable users** (no Kerberos pre-auth) and **Kerberoastable SPNs** discovered here feed
  [[Kerberos Attacks]].

## Pitfalls
- Not finding the base DN — query `namingcontexts` first (as above) instead of guessing `DC=...`.
- Anonymous bind disabled → you need a cred; go get one from SMB/web, then come back.
- Forgetting LDAP even exists on a Windows/AD box — it's your map of the domain.
