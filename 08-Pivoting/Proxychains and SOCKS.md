---
tags: [pivot, tool]
---
# Proxychains & SOCKS

> How you actually *use* a SOCKS tunnel: forcing arbitrary tools through the pivot to reach the far subnet.
> Related: [[Pivoting MOC]] · [[Port Forwarding and Tunneling]]

## What a SOCKS proxy gives you
A dynamic tunnel (`ssh -D`, `chisel R:socks`) opens a **SOCKS proxy** on your Kali (commonly 127.0.0.1:1080 for
chisel, 9050 for ssh `-D`). Any tool routed through it will send its connections *out the pivot host*, letting
you reach machines only the pivot can see. **proxychains** wraps a tool to force its traffic through that proxy.

## Configure proxychains
Edit `/etc/proxychains4.conf` (or `/etc/proxychains.conf`):
```
# bottom of file — match your tunnel's port:
[ProxyList]
socks5 127.0.0.1 1080        # chisel default
# or: socks5 127.0.0.1 9050  # ssh -D 9050 default
```
Set the mode at the top:
- `strict_chain` — use proxies in order (default, fine for one proxy).
- `dynamic_chain` — skip dead proxies (useful for multi-hop).
- `quiet_mode` — less noise.

## Use it
```bash
proxychains crackmapexec smb 10.10.20.5
proxychains evil-winrm -i 10.10.20.5 -u user -p pass
proxychains impacket-psexec corp.htb/user:pass@10.10.20.5
proxychains xfreerdp /v:10.10.20.5 /u:user /p:pass
proxychains curl http://10.10.20.5
```

## Scanning through proxychains (important caveats)
SOCKS proxies only carry **full TCP connections**, so:
```bash
# CORRECT — TCP connect scan, no ping, no DNS, specific ports (fast):
proxychains nmap -sT -Pn -n -p 21,22,80,139,445,3389,5985 10.10.20.5
```
- **`-sT`** (connect) — `-sS` SYN scans do **not** work over SOCKS (raw packets can't traverse it).
- **`-Pn`** — no host discovery (ICMP won't tunnel).
- **`-n`** — no DNS.
- **UDP won't work** over standard SOCKS either.
- It's **slow** — scan a short, targeted port list, not `-p-`. Consider Ligolo-ng for full-speed/full-feature
  scanning instead. → [[Port Forwarding and Tunneling]]

## When proxychains is too limiting → Ligolo-ng
If you need SYN scans, UDP, or tools that dislike SOCKS, use **Ligolo-ng** which presents a real network
interface — then run tools *normally* against the far subnet with no proxychains at all.

## Multi-hop (double pivot)
Chain proxies in `dynamic_chain` mode by listing multiple `socks5` lines, or layer tunnels (SOCKS through A,
then a forward through B). Track which local port reaches which subnet.

## Pitfalls  #rabbit-hole
- Port mismatch between the conf and the actual tunnel → "connection refused." Confirm with `ss -tlnp`.
- Using `-sS`/default nmap over proxychains → hangs / all-filtered. Always `-sT -Pn -n`.
- Forgetting a tool does its own DNS → leak/failure; use IPs, add `-n` where possible.
- Expecting UDP services (SNMP/DNS) through SOCKS — they won't tunnel; use Ligolo or a UDP-specific relay.
