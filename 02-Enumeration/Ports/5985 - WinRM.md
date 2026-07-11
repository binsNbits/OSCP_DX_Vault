---
tags: [service]
---
# 5985/5986 - WinRM

> Windows Remote Management. With valid creds (or a hash), `evil-winrm` gives you a clean PowerShell shell —
> the nicest way onto a Windows box once you have credentials.
> Related: [[135-139-445 - SMB]] · [[Password Attacks MOC]] · [[Windows PrivEsc MOC]] · [[AD MOC]]

## What it is
SOAP-over-HTTP remote management (5985 HTTP, 5986 HTTPS). It's the modern "SSH for Windows." You need valid
credentials **and** the user must be in **Remote Management Users** (or be an admin). It does not get you *in*
by itself — it's what you use *after* finding creds.

## Check access
```bash
crackmapexec winrm $IP -u user -p pass          # "Pwn3d!" = you can get a shell
crackmapexec winrm $IP -u users.txt -p pass.txt --continue-on-success
nxc winrm $IP -u user -H <NThash>               # pass-the-hash check
```

## Get the shell
```bash
evil-winrm -i $IP -u user -p pass
evil-winrm -i $IP -u user -H <NThash>           # pass-the-hash
evil-winrm -i $IP -u user -p pass -s /scripts/ -e /exes/   # preload PS scripts / binaries
```

### evil-winrm quality-of-life
Inside the session:
- `upload localfile C:\path` / `download C:\path localfile` — built-in file transfer (no separate server).
- `menu` → shows loaded functions.
- `Invoke-Binary /exe/Rubeus.exe args` — run a .NET assembly in memory (great for AD tools).
- Load a PowerShell script placed in the `-s` dir, then call its functions (e.g. PowerView, Sherlock).

## Why WinRM is the goal of credential attacks
The whole point of Kerberoasting / spraying / SMB looting is often "get *any* valid credential, then check
WinRM." A cracked service-account password + WinRM access = interactive foothold, then privesc. → [[AD MOC]]

## After the shell
Run through [[Windows PrivEsc MOC]] — `whoami /priv` (SeImpersonate → potato), services, credential hunting.
WinRM shells run PowerShell so tools like winPEAS/PowerUp load cleanly.

## Pitfalls
- Creds valid on SMB but WinRM says no → user isn't in Remote Management Users. Look for another user or privesc
  path; check group membership.
- 5985 closed but you have creds → try `psexec.py`/`wmiexec.py` over SMB instead. → [[135-139-445 - SMB]]
