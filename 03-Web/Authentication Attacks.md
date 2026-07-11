---
tags: [web]
---
# Authentication & Access-Control Attacks

> Getting past logins and around authorization: default creds, brute force, SQLi bypass, IDOR, broken access
> control, weak sessions/JWTs, password reset flaws.
> Related: [[Web MOC]] · [[SQL Injection]] · [[Password Attacks MOC]] · [[CMS Enumeration]]

## Order of attack on a login
1. **Default / weak creds** — `admin:admin`, product defaults, `admin:<company-in-page>`. Cheapest first.
   → [[Service Enumeration Methodology]]
2. **Found creds / reuse** — anything from configs, SMTP/LDAP enum, other services. → [[Password Attacks MOC]]
3. **SQLi auth bypass** — `admin'-- -`, `' OR 1=1-- -`. → [[SQL Injection]]
4. **Username enumeration** — different error/response for valid vs invalid user; timing differences. Build a
   user list, then target passwords.
5. **Brute force** — only with a real user + reason to expect a weak password.

## Brute forcing web logins (hydra / ffuf)
Capture the login request in Burp to get the exact params and the failure string.
```bash
# POST form (hydra http-post-form): "<path>:<body with ^USER^ ^PASS^>:<failure string>"
hydra -L users.txt -P rockyou.txt box.htb http-post-form \
  "/login:username=^USER^&password=^PASS^:Invalid credentials"
# ffuf clusterbomb (flexible; good for weird apps / CSRF tokens)
ffuf -u http://box.htb/login -X POST -d 'user=admin&pass=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -w rockyou.txt -fr 'Invalid'
```
`-fr`/failure-string tells the tool what a *wrong* login looks like so a right one stands out.

## IDOR (Insecure Direct Object Reference)
The app trusts an ID in the request without checking you own it:
```
GET /profile?id=1002    → change to id=1001, 1, 0 → read others' data
GET /api/orders/55       → increment/decrement to access other records
```
Look for numeric/guessable IDs in URLs, params, JSON, cookies. Try changing them. Reveals other users' data,
admin objects, and sometimes **credentials or password-reset tokens**.

## Broken access control / forced browsing
- Access `/admin` directly while logged in as a normal user — is it actually protected server-side, or just
  hidden in the UI?
- Change a `role=user` param/cookie to `role=admin`.
- HTTP method swap (`GET` vs `POST` vs `PUT`), or add `X-Forwarded-For: 127.0.0.1` / `X-Original-URL` to bypass
  path restrictions.

## Session & cookie attacks
- **Predictable/weak session tokens** — sequential or trivially encoded (base64 of username → forge it).
- **"Remember me" / auth cookies** holding data you can tamper (`isAdmin=false` → `true`).
- **JWT** (`eyJ...`): decode at each dot (base64). Attacks:
  - `alg: none` — strip the signature if the server accepts it.
  - Weak HMAC secret → crack: `hashcat -m 16500 jwt.txt rockyou.txt`, then re-sign with the secret.
  - `kid`/`jku` header injection in misconfigured setups.
  Tool: `jwt_tool`.

## Password reset / registration logic flaws
- Reset token predictable, leaked in response, or reusable.
- Reset tied to a `Host:`/`X-Forwarded-Host` header you control → poison the reset link to you.
- Register `admin ` (trailing space) or duplicate to hijack an account.
- Response leaks whether an email exists → username enumeration.

## Pitfalls  #rabbit-hole
- Blind rockyou brute against a rate-limited login = time sink. Enumerate users + try found creds first.
- Wrong failure string in hydra/ffuf → every attempt looks "successful" (false positives). Verify manually.
- Forgetting IDOR — it's easy to miss and often the whole box.
