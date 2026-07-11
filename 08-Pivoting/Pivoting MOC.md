---
tags: [pivot, methodology]
---
# Pivoting MOC

> A compromised host is a doorway to networks you can't reach directly. Pivoting = routing your tools through
> that host to attack the next subnet. Essential for the OSCP AD set.
> Related: [[Port Forwarding and Tunneling]] · [[Proxychains and SOCKS]] · [[AD MOC]]

## Why & when
Your Kali can reach the first target, but that target sits on a **second network** (`10.10.20.0/24`) your Kali
can't route to. Signs you need to pivot:
- A compromised host has a **second NIC** / extra `ip a` interface / `arp -a` neighbours on another subnet.
- `netstat -ano` shows services bound to **127.0.0.1** (only reachable from *on* the host).
- The exam AD set: the DC or a third host is only reachable *through* the first.

## The vocabulary
- **Local port forward** — expose a *remote* service on *your* local port. "Bring their 127.0.0.1:3306 to my
  localhost:3306."
- **Remote port forward** — expose *your* service on the *remote* side. "Let the target reach my listener."
- **Dynamic port forward (SOCKS proxy)** — a general-purpose tunnel: send *any* tool through the pivot to *any*
  host/port on the far side. The most powerful; pair with proxychains. → [[Proxychains and SOCKS]]

## Decision guide
| Situation | Use |
|---|---|
| You have SSH creds on the pivot | SSH tunneling (`-L`, `-R`, `-D`) — simplest → [[Port Forwarding and Tunneling]] |
| Only a shell (no SSH) | **chisel** (reverse SOCKS) — the OSCP workhorse → [[Port Forwarding and Tunneling]] |
| Windows pivot, no SSH | chisel.exe, or `netsh portproxy`, or Ligolo-ng |
| Need one specific port | local/remote port forward |
| Need to scan/attack a whole subnet | dynamic SOCKS + proxychains → [[Proxychains and SOCKS]] |

## The typical flow
```
1. Own host A (reachable). Discover subnet B via ip a / arp / netstat.
2. Set up a SOCKS proxy through A (chisel reverse, or ssh -D).
3. Point proxychains at that SOCKS port.
4. proxychains nmap/crackmapexec/evil-winrm ... <host on subnet B>
5. Own host B; if there's a subnet C, chain another tunnel (double pivot).
```

## Sub-notes
- [[Port Forwarding and Tunneling]] — SSH forwards, chisel, socat, netsh, Ligolo-ng, with commands.
- [[Proxychains and SOCKS]] — routing arbitrary tools through the tunnel (and its gotchas).

## Pitfalls  #rabbit-hole
- Forgetting to look for a **second interface / internal-only ports** — you can't pivot to what you didn't find.
- Trying `nmap -sS` over proxychains (SYN scans don't work through SOCKS) — use `-sT -Pn -n`. → [[Proxychains and SOCKS]]
- Tunnel dies when the shell dies — use a stable session (SSH, or chisel as a service).
