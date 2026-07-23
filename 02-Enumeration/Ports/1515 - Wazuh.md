---
tags: [service]
---
# 1515 - Wazuh / OSSEC (agent enrollment)

> A non-standard port. On modern boxes **1515/TCP is the Wazuh (OSSEC fork) agent-enrollment daemon**
> (`wazuh-authd`, TLS). Seeing it means a **Wazuh manager** is here — the real prize is its API on **55000**.
> Related: [[Service Enumeration Methodology]] · [[Public Exploit Research]] · [[Password Attacks MOC]] · [[Reverse and Bind Shells]]

## Fingerprint first — 1515 isn't a "known" port
1515 has no famous default service (IANA lists the legacy IBM `ifor-protocol`), so **confirm what's actually
there** before assuming Wazuh:
```bash
nmap -p1515 -sV $IP
openssl s_client -connect $IP:1515      # Wazuh authd is TLS — cert CN/SAN often leaks the hostname/domain
nc -nv $IP 1515                          # raw banner if not TLS
```
A TLS listener on 1515 next to **1514** (agent comms) and/or **55000** (Wazuh API, HTTPS) is the tell-tale
Wazuh manager fingerprint. Add any leaked hostname to `/etc/hosts`. → [[Enumeration MOC]]

## What Wazuh exposes (know the port map)
| Port | Role |
|---|---|
| **1515/TCP** | `wazuh-authd` — **agent enrollment** (register a new agent, TLS) |
| **1514/TCP** | agent ⇄ manager event channel (encrypted) |
| **55000/TCP** | **Wazuh REST API** (HTTPS) — where the RCE lives |
| 443/5601 | Wazuh dashboard (Kibana-based web UI) |

## Enrollment (port 1515 itself)
The manager registers agents here. If **password authentication is disabled** (a common default), *any* host can
enroll and obtain a client key — useful for planting a rogue agent or understanding the deployment:
```bash
# from an attacker box with the wazuh-agent package:
/var/ossec/bin/agent-auth -m $IP -p 1515            # request a key from the manager
```
If enrollment is password-protected you need the shared password (look for `authd.pass` / creds reuse).
→ [[Password Attacks MOC]]

## The actual foothold — Wazuh API RCE on 55000  #rabbit-hole
1515 rarely gives code exec directly; it's a **signpost**. Pivot to the API and check the version:
```bash
curl -sk https://$IP:55000/                          # confirm the Wazuh API; note the version
```
- **CVE-2025-24016** — unsafe deserialization in the DistributedAPI (`as_wazuh_object`) → **unauthenticated RCE**
  on Wazuh **≥ 4.4.0 and < 4.9.1** via the `run_as` endpoint on **55000** (CVSS 9.9). Public PoCs exist.
- Triggerable by anyone with API access — a compromised dashboard, another cluster node, or in some configs a
  compromised agent.
Read and adapt the PoC before firing. → [[Public Exploit Research]] · [[Reverse and Bind Shells]]

## Pitfalls
- **Assuming it's a printer/other service** — 1515 is *not* a printer port. `-sV` it; if it's TLS+1514+55000 it's
  Wazuh. (Printer services live on 515/631/9100 → [[9100-515-631 - Printers]].)
- **Stopping at 1515** — the port is the breadcrumb; the exploitable surface is the **API on 55000**. Always scan
  for it (`-p-` catches it; the top-1000 sweep won't). → [[Nmap Deep Dive]]
- **Wrong version window** — the RCE is version-gated (4.4.0–4.9.0). Confirm the version from the API root first.
- Rare on standard HTB Linux boxes; expect it on blue-team / SOC-themed or "monitoring server" targets.
