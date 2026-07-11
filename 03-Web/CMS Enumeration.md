---
tags: [web, tool]
---
# CMS Enumeration (WordPress / Joomla / Drupal)

> Content Management Systems are pre-built apps with huge plugin ecosystems — the core is usually patched, but
> **plugins/themes and weak admin creds** are the classic way in.
> Related: [[Web MOC]] · [[Authentication Attacks]] · [[Public Exploit Research]] · [[File Upload Attacks]]

## Recognise the CMS first
`whatweb`, Wappalyzer, or the tells:
- **WordPress** — `/wp-login.php`, `/wp-content/`, `/wp-json/`, `readme.html`.
- **Joomla** — `/administrator/`, `/components/`, `Joomla!` in source, `README.txt`.
- **Drupal** — `/user/login`, `CHANGELOG.txt`, `X-Generator: Drupal` header, `/node/`.

Pin the **exact version** (readme/changelog files, meta generator tag) → CVEs. → [[Public Exploit Research]]

## WordPress
```bash
wpscan --url http://box.htb --enumerate ap,at,u -e --api-token <optional>
# ap=all plugins, at=all themes, u=users
wpscan --url http://box.htb --enumerate u                       # just users
wpscan --url http://box.htb -U users.txt -P rockyou.txt         # password attack
```
Path to shell:
1. **Enumerate users** (`?author=1`, `/wp-json/wp/v2/users`, wpscan `-e u`).
2. **Weak/known admin password** → log in to `/wp-admin`.
3. As admin → **edit a theme's PHP** (Appearance → Theme Editor → `404.php` = webshell) or install a malicious
   plugin → RCE. → [[File Upload Attacks]] · [[Reverse and Bind Shells]]
4. Or a **vulnerable plugin** (many have upload/LFI/SQLi CVEs) — `searchsploit wordpress <plugin>`.
- `xmlrpc.php` enabled → faster/stealthier password brute (`system.multicall`), and SSRF/pingback tricks.

## Joomla
```bash
joomscan -u http://box.htb              # version, components, common vulns
droopescan scan joomla -u http://box.htb
```
Path to shell: admin at `/administrator/` (default `admin` + weak pass or found creds) → **edit a template's
PHP** for a webshell, or exploit a vulnerable component. Old Joomla has core RCEs (e.g. CVE-2015-8562).

## Drupal
```bash
droopescan scan drupal -u http://box.htb
```
- **Drupalgeddon2 (CVE-2018-7600)** / **Drupalgeddon3** — unauth RCE on Drupal 7/8. Public PoCs;
  `searchsploit drupal`. Version from `CHANGELOG.txt`.
- Admin access → enable the PHP filter module / edit a block to run PHP.

## The general CMS path-to-shell pattern
Every CMS shell follows the same shape, worth internalising:
```
find version → known core/plugin/component CVE?  ──yes──► exploit
      │  no
      ▼
get admin creds (default / weak / found / brute) ──► admin panel ──► built-in "edit PHP" feature ──► webshell
```
The "built-in code execution" is the theme/template/plugin editor almost every CMS ships to admins.

## Pitfalls  #rabbit-hole
- Grinding wpscan password brute for hours — try found/default creds and known plugin CVEs first.
- Forgetting plugins/themes — the core is patched; the third-party add-on is the hole.
- Not pinning the version → chasing the wrong CVE.
