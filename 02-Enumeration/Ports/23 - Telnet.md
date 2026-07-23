---
tags: [service]
---
# 23 - Telnet

> Plaintext remote shell — the insecure ancestor of SSH. Value: banner leaks, default/weak creds for a direct
> shell, and sniffable plaintext credentials that get reused everywhere.
> Related: [[Service Enumeration Methodology]] · [[22 - SSH]] · [[Password Attacks MOC]] · [[161 - SNMP]]

## What it is
Telnet is an unencrypted remote-login protocol on **TCP 23**. Everything — including the login and password — is
sent in the clear. On modern boxes it usually survives on legacy Unix, network gear, IoT/appliances, and printers.
When it's open, it's frequently a *direct shell* the moment you find a credential, and its banner alone often tells
you exactly what you're looking at.

## First moves — read the banner
```bash
nmap -p23 -sV --script "telnet-encryption,telnet-ntlm-info,banner" $IP
telnet $IP                 # connect and READ what it prints — device model, OS, hostname, sometimes a login hint
nc -nv $IP 23              # same, raw
```
The banner is the point: it commonly names the device/OS and version (→ `searchsploit`), and appliances sometimes
print the default credentials or a hostname right in the login prompt.

## Getting a shell
```bash
telnet $IP                 # then try weak/default logins:
#   admin:admin  root:root  root:<blank>  admin:password  device-specific defaults
```
- **Default credentials** are the main win on appliances/IoT — Google "`<device/banner>` default telnet password".
- **Reuse credentials** found anywhere else (SNMP process args, configs, other services) — telnet gives a fast
  interactive shell to test them. → [[Password Attacks MOC]] · [[161 - SNMP]]
- On Windows telnet the banner may leak domain/hostname via NTLM (`telnet-ntlm-info`).

## Brute force (only with a reason)  #rabbit-hole
```bash
hydra -L users.txt -P /usr/share/wordlists/rockyou.txt telnet://$IP -t 4
```
Telnet brute is slow and noisy — do it only with a known user + a real weak-password hint. Prefer found/default creds.

## Once in
- It's a raw shell, often as a privileged/appliance user → run through the relevant privesc note.
  → [[Linux PrivEsc MOC]] / [[Windows PrivEsc MOC]]
- If SSH is also open, pivot to it with the same creds for a stable, encrypted PTY. → [[22 - SSH]] · [[Shell Upgrade and TTY]]

## Pitfalls
- Ignoring the banner — it's the highest-value thing telnet gives you; read it before anything else.
- Forgetting plaintext creds are **reusable** — a telnet password very often unlocks SSH/SMB/web.
- Not trying default creds first on appliances/IoT — that's usually the intended path.
