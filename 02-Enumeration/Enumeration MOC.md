---
tags: [methodology]
---
# Enumeration MOC

> The start of every box. Turns a bare IP into a ranked list of leads.
> Related: [[Methodology Overview]] · [[The Enumeration Mindset]] · [[Service Enumeration Methodology]]

## The flow

```
IP ──► Full TCP scan (-p-) ──► targeted -sC -sV on open ports ──► UDP top ports
                                        │
                                        ▼
                     For each port ──► open its note ──► work the checklist
                                        │
                                        ▼
                          Findings table ──► ranked leads
```

## Step 0 — Prep

```bash
export IP=10.10.11.123
mkdir -p ~/htb/box/{nmap,loot,www,exploits}
cd ~/htb/box
```

Confirm the host is up and guess the OS from TTL (a quick sanity check, not gospel):
```bash
ping -c1 $IP     # TTL ~64 → Linux, ~128 → Windows, ~255 → network device
```

## Step 1 — Port scanning → [[Nmap Deep Dive]]

The three scans you always run:
```bash
# 1) Fast full-TCP sweep — find EVERY open port, not just the top 1000
nmap -p- --min-rate 10000 -T4 $IP -oN nmap/all-tcp.txt

# 2) Deep scan on the open ports found above (scripts + versions)
nmap -p <comma,sep,ports> -sC -sV -oN nmap/tcp-scripts.txt $IP

# 3) UDP top ports — SNMP/DNS/TFTP/SNMP/IKE live here and get skipped by beginners
sudo nmap -sU --top-ports 100 -oN nmap/udp.txt $IP
```

> Missing the full `-p-` scan (services on high ports like 8080, 8443, 27017, 50000) is the #1 reason people
> can't find the foothold. Always `-p-`.

## Step 2 — Hostname discovery (do this early, it unlocks vhosts + AD)

If any service leaks a hostname/domain (SSL cert CN, HTTP redirect, SMB, LDAP, an AD DC), add it to hosts:
```bash
echo "$IP  box.htb dc.box.htb box" | sudo tee -a /etc/hosts
```
Now revisit web with the hostname — many boxes only serve the real app on the vhost, not the raw IP.
→ [[Virtual Hosts and Subdomains]]

## Step 3 — Per-service enumeration → [[Service Enumeration Methodology]]

Open the note for each open port and work its checklist. Quick index:

| Port(s) | Service | Note |
|---|---|---|
| 21 | FTP | [[21 - FTP]] |
| 22 | SSH | [[22 - SSH]] |
| 23 | Telnet | [[23 - Telnet]] |
| 25/465/587 | SMTP | [[25 - SMTP]] |
| 53 | DNS | [[53 - DNS]] |
| 69 (UDP) | TFTP | [[69 - TFTP]] |
| 79 | Finger | [[79 - Finger]] |
| 80/443/8080/8443 | HTTP(S) | [[80-443 - HTTP and HTTPS]] → [[Web MOC]] |
| 88 | Kerberos (DC!) | [[88 - Kerberos]] |
| 110/143/993/995 | POP3/IMAP | [[110-143 - POP3 and IMAP]] |
| 111/2049 | RPCbind/NFS | [[111 - RPCbind and NFS]] |
| 135/139/445 | SMB/RPC | [[135-139-445 - SMB]] |
| 161 (UDP) | SNMP | [[161 - SNMP]] |
| 389/636/3268 | LDAP | [[389 - LDAP]] |
| 512/513/514 | R-services | [[512-513-514 - R-services]] |
| 515/631/9100 | Printers (LPD/IPP/raw) | [[9100-515-631 - Printers]] |
| 623 (UDP) | IPMI/BMC | [[623 - IPMI]] |
| 873 | rsync | [[873 - rsync]] |
| 1099 | Java RMI | [[1099 - Java RMI]] |
| 1515 | Wazuh/OSSEC enrollment | [[1515 - Wazuh]] |
| 1433 | MSSQL | [[1433 - MSSQL]] |
| 1521 | Oracle TNS | [[1521 - Oracle TNS]] |
| 2375/2376 | Docker API | [[2375 - Docker API]] |
| 3306 | MySQL | [[3306 - MySQL]] |
| 3389 | RDP | [[3389 - RDP]] |
| 5432 | PostgreSQL | [[5432 - PostgreSQL]] |
| 5900 | VNC | [[5900 - VNC]] |
| 5985/5986 | WinRM | [[5985 - WinRM]] |
| 6379 | Redis | [[6379 - Redis]] |
| 6667/6697 | IRC | [[6667 - IRC]] |
| 8009 | AJP (Tomcat) | [[8009 - AJP]] |
| 9200/9300 | Elasticsearch | [[9200 - Elasticsearch]] |
| 11211 | Memcached | [[11211 - Memcached]] |
| 27017 | MongoDB | [[27017 - MongoDB]] |

## Step 4 — Build the findings table & rank

For every port, fill in: **service → exact version → interesting output → lead**. Then rank leads by
*likelihood of code exec/creds × cheapness to try*. Start with the top lead; keep the rest as a queue.

## Common non-standard ports (recognise the service, not the port)

Boxes love moving services to odd ports to punish people who assume. Always trust `-sV`, not the number.
- 8080/8000/8443/8888 → alt HTTP (Tomcat, dev servers, proxies)
- 2222 → alt SSH
- 3000 → Node apps / Grafana / Gitea
- 5000 → Flask / Docker registry
- 9200/9300 → Elasticsearch → [[9200 - Elasticsearch]]
- 27017 → MongoDB → [[27017 - MongoDB]]
- 11211 → Memcached → [[11211 - Memcached]]
- 50000 → SAP / Jenkins-ish
- 8009 → AJP (Tomcat — Ghostcat CVE-2020-1938) → [[8009 - AJP]]
- 1515 → Wazuh/OSSEC agent enrollment (→ API RCE on 55000) → [[1515 - Wazuh]]
- 9100/515/631 → printers (PRET, pass-back, CUPS RCE) → [[9100-515-631 - Printers]]

If `-sV` can't ID a port, **netcat to it and read the banner**: `nc -nv $IP <port>`.
