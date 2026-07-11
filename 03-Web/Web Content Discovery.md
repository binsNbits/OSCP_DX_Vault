---
tags: [web, tool]
---
# Web Content Discovery

> Finding the pages/files/dirs the app doesn't link to: admin panels, backups, configs, dev endpoints, APIs.
> Related: [[Web MOC]] · [[Virtual Hosts and Subdomains]] · [[Wordlists]]

## The idea
Web servers happily serve files that aren't linked anywhere. Brute-forcing paths from a wordlist reveals the
hidden attack surface. This is one of the highest-yield activities on any web box — the foothold is often a
page you had to *guess the name of*.

## Directory & file brute forcing
```bash
# ffuf — fast, the modern default
ffuf -u http://$IP/FUZZ -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
     -e .php,.txt,.html,.bak,.zip -mc 200,204,301,302,307,401,403 -ac

# feroxbuster — recursive by default (auto-dives into found dirs)
feroxbuster -u http://$IP -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt \
     -x php,txt,bak,zip,html

# gobuster — simple and reliable
gobuster dir -u http://$IP -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt \
     -x php,txt,html,bak -t 40
```

### The flags that matter
- **`-e` / `-x` (extensions)** — *the* most-forgotten setting. On a PHP site, fuzz `.php`; on IIS, `.aspx`.
  Also always add `.bak .old .txt .zip .tar.gz ~` to catch backups of source code (which leak creds/logic).
- **`-mc` / status matching** — don't ignore `403` (exists but forbidden — maybe reachable another way) or
  `401` (auth required — a target). `-ac` (ffuf autocalibrate) filters bogus wildcard responses.
- **Recursion** — feroxbuster does it automatically; with gobuster/ffuf, re-fuzz interesting subdirs manually.
- **`-fs` / `-fw` (ffuf filters)** — filter by response size/words to cut noise when a site returns 200 for
  everything (soft-404s).

## Choosing a wordlist → [[Wordlists]]
- Start: `directory-list-2.3-medium.txt` or `raft-medium-directories.txt`.
- Files: `raft-medium-files.txt`.
- Tech-specific: SecLists has per-stack lists (`CMS/`, `Web-Content/` subdirs).
- Big/slow only when small ones fail — bigger wordlist is a valid "go deeper" move. → [[The Enumeration Mindset]]

## What to look for in results
- **Admin panels** (`/admin`, `/manager`, `/phpmyadmin`, `/wp-admin`) → default creds, then exploit.
- **Backups & source** (`.bak`, `.zip`, `.git/`, `config.php.old`) → read for creds & logic.
- **Dev/debug** (`/dev`, `/test`, `/api`, `/actuator`, `/server-status`) → often unauth and leaky.
- **Uploads** (`/uploads`, `/files`) → where your webshell will land. → [[File Upload Attacks]]
- **Config files** (`/config`, `.env`, `web.config`, `settings.py`) → DB creds, API keys.

## Exposed `.git` — a mini-jackpot
If `/.git/` is served, reconstruct the whole source (with history → deleted secrets):
```bash
git-dumper http://$IP/.git/ ./loot-git
# then: git log -p   → hunt for creds in old commits
```

## Special files to always check by hand
```
/robots.txt  /sitemap.xml  /.git/  /.svn/  /.env  /server-status  /phpinfo.php
/backup.zip  /web.config  /crossdomain.xml  /.well-known/security.txt
```

## Pitfalls  #rabbit-hole
- No extensions → you miss the actual pages on a PHP/ASPX site. Always set `-x/-e`.
- Ignoring 403/401 as "dead" — they mark real, protected content worth attacking.
- Fuzzing the IP when the app lives on a vhost → 0 results; find the hostname first. → [[Virtual Hosts and Subdomains]]
- Soft-404s (site returns 200 for everything) → use size/word filters (`-fs`, `-ac`).
