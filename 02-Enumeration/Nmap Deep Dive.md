---
tags: [tool, methodology]
---
# Nmap Deep Dive

> The one tool you must understand at the mechanism level, not just copy-paste.
> Related: [[Enumeration MOC]] · [[Service Enumeration Methodology]]

## What nmap actually does (so the flags make sense)

Nmap sends crafted packets and infers state from the *responses*. Understanding the handshake explains every
scan type:

- **TCP connect (`-sT`)** — completes the full 3-way handshake (SYN → SYN/ACK → ACK). No root needed. Slower,
  noisier, logged by the app. Nmap falls back to this automatically when you're not root.
- **SYN / "half-open" (`-sS`)** — sends SYN, sees SYN/ACK (open) or RST (closed), then sends RST to tear down
  before the handshake completes. Faster, stealthier, **needs root**. This is the default when you're root.
- **UDP (`-sU`)** — UDP is connectionless, so "open" is inferred from *absence*: no reply (or an app-layer
  reply) = open|filtered; an **ICMP port-unreachable** = closed. This is why UDP scans are slow (waiting for
  timeouts) and ambiguous. Needs root.

### Port states
- **open** — something is listening and replied.
- **closed** — host replied but nothing listening (RST for TCP).
- **filtered** — no reply / dropped, usually a firewall. Nmap can't tell open from closed.
- **open|filtered** — common on UDP: no response, could be either.

> Reading states matters: a wall of `filtered` means a firewall is dropping packets — try `-Pn`, different
> source ports, or accept that only a few ports are reachable.

## The scan sequence you run on every box

```bash
# 1. FULL TCP — every one of the 65535 ports, fast. This is non-negotiable.
nmap -p- --min-rate 10000 -T4 $IP -oN nmap/all-tcp.txt
```
- `-p-` = all 65535 ports (default is only the top 1000; foothold is often on a high port).
- `--min-rate 10000` = send ≥10k packets/sec (fast on HTB's stable network; lower it on flaky VPNs).
- `-T4` = aggressive timing template (parallelism + shorter timeouts). `-T5` is faster but drops results.
- `-oN` = human-readable output file. Also learn `-oA <base>` (writes .nmap/.gnmap/.xml at once).

```bash
# 2. DEEP scan on just the open ports (extract them from step 1 first)
ports=$(grep -oP '^\d+' nmap/all-tcp.txt | paste -sd,)
nmap -p$ports -sC -sV -O -oN nmap/deep.txt $IP
```
- `-sV` = **version detection** — probes each port and matches banners against nmap's DB. This is the flag that
  turns "http" into "Apache httpd 2.4.49", which turns into a CVE. The most important flag for finding exploits.
- `-sC` = run the **default NSE script set** (`--script=default`) — safe, useful scripts: grabs SMB shares,
  anon FTP, HTTP titles, SSL certs (hostnames!), etc. Great free enumeration.
- `-O` = OS detection (best-effort, needs root).
- `-A` = aggressive: `-sC -sV -O --traceroute` all at once. Convenient but noisy; fine on HTB.

```bash
# 3. UDP top ports — do NOT skip. SNMP(161)/DNS(53)/TFTP(69)/SNMP/IKE(500)/NTP(123) live here.
sudo nmap -sU --top-ports 100 --open -oN nmap/udp.txt $IP
```
UDP is slow; top-100 is a good balance. If you have time, `--top-ports 1000`.

## Useful flags & when

| Flag | Does | Use when |
|---|---|---|
| `-Pn` | Skip host discovery, treat as up | Host drops pings (Windows FW). If `-p-` finds nothing, retry with `-Pn`. |
| `-sV --version-intensity 9` | Try every version probe | A port's version won't ID |
| `--script <name>` | Run specific NSE script(s) | Targeted checks (see below) |
| `-6` | IPv6 | Target has an IPv6 address |
| `-oA base` | All 3 output formats | Always, honestly |
| `--reason` | Show *why* nmap thinks a port is in a state | Debugging filtered/weird results |
| `-p <n>` | Specific ports | Re-checking one service |
| `-sT` | Full connect scan | You're not root, or through a proxychains SOCKS tunnel (`-sS` doesn't work over proxychains) |

## NSE (Nmap Scripting Engine) — the built-in exploit-lite toolbox

Scripts live in `/usr/share/nmap/scripts/`. Search them:
```bash
ls /usr/share/nmap/scripts/ | grep smb
nmap --script-help "smb-vuln-*"
```
Categories worth knowing: `default`, `safe`, `vuln`, `discovery`, `brute`, `auth`, `exploit`.

High-value examples (each cross-referenced in the relevant service note):
```bash
nmap -p445 --script "smb-enum-shares,smb-enum-users,smb-os-discovery" $IP   # → [[135-139-445 - SMB]]
nmap -p445 --script "smb-vuln-ms17-010" $IP                                  # EternalBlue check
nmap -p139,445 --script smb-protocols $IP                                    # SMBv1 present?
nmap -p21 --script "ftp-anon,ftp-vsftpd-backdoor" $IP                        # → [[21 - FTP]]
nmap -p80 --script "http-enum,http-title,http-headers" $IP                   # → [[Web MOC]]
nmap --script "vuln" $IP                                                     # broad vuln sweep (noisy/slow)
```

> `--script vuln` is a decent *second-pass* net, but it is not a substitute for identifying versions and
> researching them yourself. It misses a lot and gives false positives.

## Speed vs. reliability tradeoffs

- On HTB's network `--min-rate 10000 -T4` is safe. On a lossy VPN, high rates *drop* open ports silently —
  if a re-scan finds different ports, slow down (`--min-rate 1000`, `-T3`).
- Always re-run the deep `-sC -sV` scan if the fast scan was aggressive; confirm the port list is stable.

## Alternatives / complements

- **`rustscan`** / **`masscan`** — much faster full-port sweeps; pipe results into nmap for `-sV`. Handy but
  learn nmap first; the exam box has nmap.
  `rustscan -a $IP -- -sC -sV`
- **`nc -nv $IP <port>`** — when nmap can't ID a service, banner-grab manually.
- **autorecon** — automates the whole sequence above and per-service tooling. Great for labs; understand what
  it runs so you can do it by hand (some exam scenarios discourage heavy automation).

## Pitfalls / rabbit holes  #rabbit-hole
- Only scanning top-1000 and declaring "only 2 ports" — always `-p-`.
- Forgetting UDP entirely — SNMP is a classic missed foothold/privesc.
- Trusting a version blindly — nmap sometimes mis-IDs; confirm by hand (`nc`, HTTP headers).
- Scanning through proxychains with `-sS` — use `-sT -Pn -n` over SOCKS. → [[Proxychains and SOCKS]]
