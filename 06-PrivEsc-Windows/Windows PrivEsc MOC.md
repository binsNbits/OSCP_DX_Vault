---
tags: [privesc-windows, methodology]
---
# Windows PrivEsc MOC

> Low-priv Windows shell → SYSTEM/Administrator. Same loop, Windows-flavoured.
> Related: [[Foothold MOC]] · [[5985 - WinRM]] · [[Password Attacks MOC]] · [[AD MOC]]

## First moves (in order)
```
1. whoami /all        → your privileges & groups (the #1 tell)
2. systeminfo         → OS build/patches (→ kernel exploits) + arch
3. Run winPEAS + PowerUp, read carefully  → [[Windows Enumeration]]
4. Work the checklist below
5. SYSTEM → grab proof.txt → screenshot (whoami + ip + flag)
```

## The privilege check that decides everything
```cmd
whoami /priv
```
- **SeImpersonatePrivilege / SeAssignPrimaryToken** → **Potato** attack → instant SYSTEM. Most common service-
  account privesc. → [[Token Impersonation and Potatoes]]
- **SeBackupPrivilege** → read any file (dump SAM/SYSTEM, `ntds.dit`). → [[Credential Hunting Windows]]
- **SeRestorePrivilege / SeTakeOwnership** → overwrite protected files → SYSTEM.
- **SeDebugPrivilege** → inject into SYSTEM processes.
- **SeLoadDriverPrivilege** → load a vulnerable driver.
`whoami /groups` — are you in a privileged group (Administrators, Backup Operators, DnsAdmins)?

## The checklist

| # | Vector | Check | Note |
|---|---|---|---|
| 1 | **Token privileges** | `whoami /priv` (SeImpersonate!) | [[Token Impersonation and Potatoes]] |
| 2 | **Service misconfigs** | unquoted paths, weak perms, weak registry | [[Service Exploits]] |
| 3 | **Stored credentials** | files, registry, SAM, Credential Manager, autologon | [[Credential Hunting Windows]] |
| 4 | **AlwaysInstallElevated** | registry policy → MSI as SYSTEM | [[Registry and AlwaysInstallElevated]] |
| 5 | **Scheduled tasks** | tasks running as SYSTEM you can influence | [[Service Exploits]] |
| 6 | **Startup / autoruns** | writable autorun binaries | [[Service Exploits]] |
| 7 | **Installed software** | vulnerable 3rd-party apps/services | [[Public Exploit Research]] |
| 8 | **OS exploit** | missing patches (`systeminfo`) | see below |
| 9 | **AD context** | domain privesc if joined | [[AD MOC]] |

## Baseline enumeration commands
```cmd
whoami /all
systeminfo
hostname & ipconfig /all
net user & net user %username% & net localgroup administrators
netstat -ano            & :: internal-only services
tasklist /svc
sc query & wmic service list brief
schtasks /query /fo LIST /v
wmic product get name,version         :: installed software
cmdkey /list                          :: saved credentials
```
PowerShell equivalents where cmd is limited; and prefer winPEAS for coverage. → [[Windows Enumeration]]

## Automated helpers
- **winPEASx64.exe** / **winPEAS.bat** — the standard sweep; highlights likely vectors.
- **PowerUp.ps1** (`Invoke-AllChecks`) — service/registry/DLL misconfigs, with ready exploit functions.
- **SharpUp.exe** — compiled PowerUp.
- **Seatbelt.exe** — host survey (creds, autoruns, tokens).
- **accesschk.exe** — check object permissions (services, files, registry) manually.
→ [[Windows Enumeration]] · [[File Transfers]]

## OS/kernel exploits (fallback)
From `systeminfo`, find missing patches:
```cmd
systeminfo > sysinfo.txt        :: then feed to Windows-Exploit-Suggester (offline) or WES-NG
wes.py sysinfo.txt
```
Well-known LPEs: **PrintNightmare (CVE-2021-34527)**, **HiveNightmare/SeriousSAM (CVE-2021-36934)**,
**CVE-2020-0796 SMBGhost**, older **MS16-032 / MS15-051 / MS16-135**. Confirm build before firing.

## Mindset  #oscp-tip
On modern Windows, the top intended vectors are: **SeImpersonate → Potato**, **service/registry
misconfigurations**, and **stored credentials**. Check `whoami /priv` and hunt creds *before* reaching for
kernel exploits. Automated tools find most of it — but confirm and understand each finding for the report.
