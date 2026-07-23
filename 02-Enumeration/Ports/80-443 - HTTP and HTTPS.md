---
tags: [service, web]
---
# 80/443 - HTTP and HTTPS (also 8080/8443/8000/...)

> The single most productive service on modern boxes — the foothold is here more often than anywhere else. This
> note is the **port-level entry point**; the full attack surface lives in [[Web MOC]].
> Related: [[Web MOC]] · [[Service Enumeration Methodology]] · [[Virtual Hosts and Subdomains]] · [[Web Content Discovery]]

## What it is
HTTP (80) and HTTP-over-TLS (443) serve web applications — the richest attack surface on most targets. Because
web apps are custom code, they carry custom bugs (SQLi, LFI, upload, command injection, SSTI, deserialization),
which is why they beat every other service for foothold likelihood. **Alt ports** (8080, 8443, 8000, 8888, 3000,
5000, 50000) are the same thing on a different number — trust `-sV`, not the port. → [[Service Enumeration Methodology]]

## First moves — fingerprint the stack
```bash
nmap -p80,443 -sV --script "http-headers,http-title,http-methods,http-enum,ssl-cert" $IP
whatweb http://$IP                       # server, CMS, frameworks, versions
curl -sI http://$IP                      # headers: Server, X-Powered-By, Set-Cookie (tech tells)
curl -sI https://$IP --insecure          # do the SAME for 443 — it can serve a DIFFERENT app
```
Every version string → `searchsploit`. A recognised CMS (WordPress/Joomla/Drupal) → [[CMS Enumeration]].

## Two things people miss at the port level
- **The TLS certificate leaks hostnames.** Read the cert CN/SAN — it routinely hands you the real vhost/domain,
  which you then add to `/etc/hosts` and re-enumerate. → [[Virtual Hosts and Subdomains]]
  ```bash
  openssl s_client -connect $IP:443 </dev/null 2>/dev/null | openssl x509 -noout -subject -ext subjectAltName
  ```
- **80 ≠ 443 ≠ 8080.** Each port can host a completely different application. Enumerate every HTTP port separately;
  don't assume 443 is just 80 with TLS.

## Then go to the Web MOC
Once you know the stack and hostnames, the actual methodology (manual browsing, content discovery, mapping inputs
to attack classes) is one big flow — don't duplicate it here:
- **[[Web MOC]]** — the full web enumeration order + the "if you see X, try attack Y" table.
- **[[Web Content Discovery]]** — hidden dirs/files (with extensions!).
- **[[Virtual Hosts and Subdomains]]** — the real app is often on a vhost, not the raw IP.

## Pitfalls
- Treating a "It works!"/default page as a dead end — fuzz for content and check for vhosts before moving on.
  → [[Web Content Discovery]] · [[Virtual Hosts and Subdomains]]
- Skipping 443 (or an alt port) because 80 "looked done." Enumerate each independently.
- Not reading the cert / JS / HTML comments before launching scanners — the answer is often handed to you.
