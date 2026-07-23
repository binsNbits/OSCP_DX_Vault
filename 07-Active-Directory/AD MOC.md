---
tags: [ad, methodology]
---
# Active Directory MOC

> The 40-point exam set. AD is a *network* game: compromise one account, use it to enumerate the domain, find a
> path to Domain Admin, and move host to host. Learn this until it's routine.
> Related: [[135-139-445 - SMB]] · [[389 - LDAP]] · [[88 - Kerberos]] · [[Password Attacks MOC]] · [[Pivoting MOC]]

## The AD attack lifecycle
```
1. Get an initial foothold on ONE domain host (web/service/creds)  → [[Foothold MOC]]
2. Get ANY valid domain credential (even low-priv)
3. Enumerate the domain → map users, groups, ACLs, sessions        → [[AD Enumeration]] + BloodHound
4. Harvest more creds: Kerberoast, AS-REP, secretsdump, LSASS      → [[Kerberos Attacks]] + [[Credential Access and Movement]]
5. Find & walk the shortest path to Domain Admin (BloodHound)      → [[AD PrivEsc and Domain Dominance]]
6. Move laterally (PtH, PtT, WinRM, psexec) host to host           → [[Credential Access and Movement]]
7. Own the DC → DCSync / dump NTDS → total domain compromise       → [[AD PrivEsc and Domain Dominance]]
```

## Mental model: it's all about credentials + trust
AD is a giant credential database (in LDAP) plus an authentication system (Kerberos + NTLM). Almost every AD
attack is one of:
- **Get a credential** (crack, roast, dump, spray, relay).
- **Use a credential** somewhere it's trusted (another host, a service, the DC).
- **Abuse a trust/ACL** (a permission one object has over another) to escalate.
BloodHound exists to *show you the graph of who-can-reach-what*, so you stop guessing.

## Key vocabulary (know these cold)
- **Domain / DC** — the DC is the authority; owning it owns the domain.
- **NTLM hash** — the user's password hash; usable directly (**pass-the-hash**) without cracking.
- **Kerberos TGT / TGS** — tickets; stealable/forgeable (**pass-the-ticket**, golden/silver tickets).
- **SPN (Service Principal Name)** — links a service to an account; enables **Kerberoasting**.
- **Pre-auth** — if disabled on a user → **AS-REP roasting**.
- **ACL/ACE** — object permissions (GenericAll, WriteDACL, etc.) → escalation edges in BloodHound.

## Sub-notes
- [[AD Enumeration]] — from zero creds and from a first credential; BloodHound.
- [[Kerberos Attacks]] — AS-REP roast, Kerberoast, delegation, golden/silver tickets.
- [[Credential Access and Movement]] — dumping creds and moving host to host (PtH/PtT/psexec/WinRM).
- [[AD PrivEsc and Domain Dominance]] — ACL abuse, DCSync, NTDS dump, persistence.

## The exam-day AD routine  #oscp-tip
1. Foothold one host → get any domain cred (often from web/service/config).
2. `bloodhound-python` or SharpHound → load into BloodHound → **"Shortest Path to Domain Admins."**
3. In parallel: **Kerberoast** + **AS-REP roast** → crack offline. → [[Kerberos Attacks]]
4. **secretsdump / mimikatz** on each owned host → new hashes → **spray/PtH** across hosts.
   → [[Credential Access and Movement]]
5. Walk BloodHound edges to DA → **DCSync** → dump the whole domain. → [[AD PrivEsc and Domain Dominance]]
6. You generally need the **whole chain** for the 40 points — don't stop at one host.

## Toolbelt
- **Enumeration:** `nxc`/crackmapexec, `bloodhound-python`/SharpHound, `ldapsearch`, `rpcclient`, `enum4linux-ng`.
- **Kerberos:** impacket `GetUserSPNs.py`, `GetNPUsers.py`, `Rubeus.exe`.
- **Movement:** impacket `psexec/wmiexec/smbexec/secretsdump`, `evil-winrm`, `mimikatz`.
- **Cracking:** `hashcat`, `john`. → [[Password Attacks MOC]]

## Pitfalls  #rabbit-hole
- Treating AD hosts as isolated boxes — the *creds from host A* are the key to host B.
- Skipping BloodHound and manually guessing paths — collect data early, let the graph guide you.
- Locking out accounts by spraying without checking the password policy (`--pass-pol`). → [[135-139-445 - SMB]]
- Clock skew breaking Kerberos → sync time to the DC (`ntpdate`/`rdate`) before roasting/PtT.
