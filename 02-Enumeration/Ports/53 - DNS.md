---
tags: [service]
---
# 53 - DNS

> Domain Name System. Main value: **zone transfer** dumps every hostname, and it reveals AD structure.
> Related: [[Service Enumeration Methodology]] · [[Virtual Hosts and Subdomains]] · [[AD MOC]]

## What it is
Maps names ↔ IPs. On a target, a DNS server may hold the whole map of the internal environment. TCP/53 usually
means a full name server (zone transfers use TCP); UDP/53 is normal lookups. In AD, the DC is usually the DNS
server, so DNS records reveal the domain layout.

## First moves — find the domain name first
You need a domain to query. Get it from: SSL certs, SMB/LDAP, the nmap `-sC` output, HTTP redirects, or reverse
lookup:
```bash
nslookup $IP $IP          # PTR record → hostname
dig @$IP -x $IP           # reverse lookup
dig @$IP ANY box.htb      # everything the server will tell you
```

## Zone transfer (AXFR) — the jackpot
A misconfigured server hands you *every record* — all subdomains/hosts at once:
```bash
dig @$IP axfr box.htb
host -l box.htb $IP
fierce --domain box.htb --dns-servers $IP
```
If it works you get a full list of hostnames → add them all to `/etc/hosts` → new vhosts and new hosts to
attack. → [[Virtual Hosts and Subdomains]]

## If AXFR is refused — brute subdomains
```bash
dnsenum --dnsserver $IP box.htb
gobuster dns -d box.htb -r $IP -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

## In Active Directory
The DC's DNS reveals infrastructure:
```bash
dig @$IP SRV _ldap._tcp.dc._msdcs.box.htb     # locate domain controllers
nslookup -type=SRV _kerberos._tcp.box.htb $IP
```
These SRV records are how you find DCs and services in an AD env. → [[AD MOC]]

## Pitfalls
- Not knowing the domain name → nothing to query. Hunt for it in certs/SMB/LDAP first.
- Trying AXFR against UDP — zone transfers are **TCP**. `dig` handles this, but know why `nc -u` won't work.
- Forgetting to add *all* discovered hostnames to `/etc/hosts` — vhosts won't resolve otherwise.
