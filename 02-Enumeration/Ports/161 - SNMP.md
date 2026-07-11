---
tags: [service]
---
# 161 - SNMP (UDP)

> Simple Network Management Protocol. Beginners skip it (it's UDP); it leaks a *staggering* amount —
> processes, users, running software, sometimes plaintext credentials in process arguments.
> Related: [[Service Enumeration Methodology]] · [[Nmap Deep Dive]] · [[Password Attacks MOC]]

## Why it's missed and why it matters
SNMP is **UDP/161**, so a TCP-only scan never sees it. This is the single most common "there was a whole extra
service I didn't scan" mistake. When present with a weak community string, SNMP is essentially a read-only
window into the machine's internals.

## Find it
```bash
sudo nmap -sU -p161 --script "snmp-info" $IP
sudo nmap -sU --top-ports 100 $IP        # SNMP is why you always UDP-scan
```

## Community strings = the "password"
SNMPv1/v2c auth is just a **community string**. Defaults are `public` (read) and `private` (read-write). Guess it:
```bash
onesixtyone -c /usr/share/seclists/Discovery/SNMP/common-snmp-community-strings.txt $IP
```

## Walk it (dump everything)
```bash
snmpwalk -v2c -c public $IP                    # dump the whole MIB tree
snmpwalk -v2c -c public $IP NET-SNMP-EXTEND-MIB::nsExtendObjects   # custom scripts/output
snmp-check $IP -c public                        # pretty, human-readable summary (best first look)
```
`snmp-check` is the friendliest — it organises the dump into system info, users, processes, network, software.

## The high-value OIDs (what to grep for)
| OID | Gives you |
|---|---|
| `1.3.6.1.2.1.25.4.2.1.2` | **Running processes** — and their **command-line args** (creds passed on CLI!) |
| `1.3.6.1.2.1.25.6.3.1.2` | **Installed software** (versions → CVEs) |
| `1.3.6.1.4.1.77.1.2.25` | **User accounts** (Windows) |
| `1.3.6.1.2.1.25.4.2.1.4` | Process paths |
| `1.3.6.1.2.1.6.13.1.3` | Listening TCP ports (internal services) |
| `1.3.6.1.2.1.25.1.6.0` | Number of processes / system uptime |

```bash
snmpwalk -v2c -c public $IP 1.3.6.1.2.1.25.4.2.1.2   # processes — read these lines carefully
```
> The gold is **process command lines**: admins run things like `connect --user admin --password S3cr3t`, and
> SNMP shows the full argv. That's a free credential. → [[The Enumeration Mindset]]

## After SNMP
- Usernames found → spray/brute other services. → [[Password Attacks MOC]]
- Credentials in process args → try SSH/SMB/web immediately.
- Software versions → searchsploit.
- Internal listening ports → hints for [[Pivoting MOC]].

## SNMPv3
If it's v3, community strings don't apply — it uses users + auth. Enumerate usernames with `snmpwalk` v3 probes
or `snmp-check`; brute with `hydra snmp` only if you have a user. Less common on OSCP.

## Pitfalls
- Not UDP-scanning at all — the classic miss.
- Running `snmpwalk` without `snmp-check` and drowning in raw OIDs — use `snmp-check` first, then targeted OIDs.
- Only trying `public` — also try `private`, `community`, and `onesixtyone` the wordlist.
