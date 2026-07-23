---
tags: [service]
---
# 69 - TFTP (UDP)

> Trivial FTP over **UDP** — no auth, no directory listing. It's easy to miss (UDP), and it lets you read and
> often *write* files blindly by name.
> Related: [[Service Enumeration Methodology]] · [[21 - FTP]] · [[Nmap Deep Dive]] · [[File Transfers]]

## What it is
A stripped-down file transfer protocol on **UDP 69**: no authentication, no login, and crucially **no way to
list files** — you must already know a filename to `get` it. Common on network gear, PXE/boot setups, and
appliances. Because it's UDP, beginners skip it — always include UDP in your scans.

## First moves
```bash
sudo nmap -sU -p69 -sV $IP        # UDP scan — 69 is invisible to a normal TCP scan
tftp $IP
tftp> get <filename>              # e.g. get boot.ini / get config
tftp> put localfile               # test whether you can WRITE (often you can)
tftp> quit
```

## Read useful files (you must guess the name)
No listing means you leverage known paths and hints from other services (web source, SNMP, docs):
```bash
tftp $IP -c get /etc/passwd       # long shot; more often app/appliance config files
tftp $IP -c get config
tftp $IP -c get running-config    # network devices
```

## Write angle → foothold  #rabbit-hole
Anonymous **write** is the interesting case. If TFTP's root is served by a web server, or you can drop into a
path that gets executed, that's a foothold:
```bash
tftp $IP -c put shell.php         # then browse to it if it lands in a web root → [[File Upload Attacks]]
```
TFTP is also handy as a **file-transfer channel** onto a target you already have limited exec on (Windows has a
built-in `tftp` client) → [[File Transfers]].

## Pitfalls
- **Missing it entirely** because you never ran a UDP scan — UDP top-ports scan every box. → [[Nmap Deep Dive]]
- Expecting a directory listing — there is none; you need exact filenames (mine other services for them).
- UDP scans are slow/unreliable — confirm with `tftp` directly if nmap is ambiguous.
