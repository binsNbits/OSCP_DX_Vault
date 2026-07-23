---
tags: [web, methodology]
---
# Web MOC (port 80 / 443 / 8080 / ...)

> On modern HTB/OSCP boxes the foothold is on the web more often than anywhere else. This is the attack-surface
> map for anything speaking HTTP.
> Related: [[80-443 - HTTP and HTTPS]] · [[Enumeration MOC]] · [[Service Enumeration Methodology]] · [[00-Home]]

## The web enumeration order (work top to bottom)

```
1. Fingerprint  → what stack is this? (server, framework, CMS, versions)
2. Manual browse → USE the app as a user. Every feature is attack surface.
3. Read source   → HTML comments, JS files, robots.txt, sitemap, error pages
4. Content discovery → hidden dirs & files (with extensions!)
5. Vhost/subdomain discovery → the real app is often on a vhost, not the IP
6. Map inputs    → every param, form, header, cookie, upload, API endpoint
7. Attack        → match each input to an attack class (below)
```

## Step 1 — Fingerprint the stack
```bash
whatweb http://$IP                       # server, CMS, frameworks, versions
curl -sI http://$IP                      # headers: Server, X-Powered-By, Set-Cookie (tech tells)
nmap -p80 --script "http-headers,http-title,http-methods,http-enum" $IP
```
Browser extension **Wappalyzer** does this live. Note: server (Apache/nginx/IIS), language (PHP/ASP.NET/Node/
Python), framework, and **any CMS** (→ [[CMS Enumeration]]). Every version string → searchsploit.

## Step 2 — Actually use the app
Click every link. Register an account. Log in. Submit every form. Watch the URL and the requests (Burp). You are
mapping **inputs** — each one is a candidate for an attack class. This manual pass finds logic bugs and hidden
features that no scanner will.

## Step 3 — Read the source (free clues)
- **View source** — HTML comments (`<!-- TODO: remove admin/... -->`), hidden fields, dev notes.
- **JavaScript files** — endpoints, API keys, hidden parameters, client-side logic to bypass. Read them.
- `robots.txt`, `sitemap.xml`, `/.well-known/`, `security.txt` — free path hints.
- **Error pages / stack traces** — leak paths, versions, framework. Trigger them deliberately.

## Step 4 — Content discovery → [[Web Content Discovery]]
Hidden admin panels, backups, configs, dev endpoints.

## Step 5 — Vhosts & subdomains → [[Virtual Hosts and Subdomains]]
The IP may show a placeholder while the real app answers only to `Host: app.box.htb`.

## Step 6/7 — Match inputs to attack classes

| If you see... | Consider | Note |
|---|---|---|
| A login form | default creds, SQLi auth bypass, brute | [[Authentication Attacks]] · [[SQL Injection]] |
| `?page=`, `?file=`, `?include=` | LFI/RFI, path traversal | [[Local and Remote File Inclusion]] |
| A search / any DB-backed field | SQL injection | [[SQL Injection]] |
| A field reflected back to you | XSS; if server-side template → SSTI | [[Cross-Site Scripting]] · [[Server-Side Template Injection]] |
| `ping`, `nslookup`, converters, "run" | OS command injection | [[Command Injection]] |
| File upload (avatar, doc, import) | webshell upload, filter bypass | [[File Upload Attacks]] |
| XML input / SOAP / SAML | XXE | [[XXE]] |
| A known CMS (WordPress/Joomla/Drupal) | plugin CVEs, weak admin | [[CMS Enumeration]] |
| Serialized blobs in cookies/params (`rO0`, `O:`, base64 objects) | insecure deserialization | [[Insecure Deserialization]] |
| `id=1`, `user=2` in URL | IDOR / broken access control | [[Authentication Attacks]] |
| A known product + version | public exploit / CVE | [[Public Exploit Research]] |

## The proxy: Burp Suite (use it for everything)
Route the browser through **Burp** (Community is fine). It logs every request, lets you **Repeater** (replay &
tweak requests) and **Intruder** (fuzz — slow on Community; use `ffuf` for speed). Seeing the raw requests is
how you understand parameters, cookies, and headers you can attack. Set browser proxy → 127.0.0.1:8080, install
Burp's CA cert for HTTPS.

## Golden rules  #oscp-tip
- **HTTPS ≠ HTTP.** Enumerate both 80 and 443 separately; they can serve different apps.
- **The IP and the vhost can differ.** Always find the hostname and re-enumerate.
- **Content discovery must include file extensions** relevant to the stack (`.php`, `.aspx`, `.txt`, `.bak`).
- **Read JS and comments** before running any scanner — the answer is often handed to you.

## Pitfalls  #rabbit-hole
- Auto-scanning (nikto/wpscan) without manually using the app → miss logic bugs and hidden features.
- Only fuzzing directories, never files/extensions → miss `config.php.bak`, `backup.zip`.
- Ignoring 443 or an alternate port because 80 "looked done."
