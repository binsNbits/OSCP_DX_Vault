---
tags: [service]
---
# 25 - SMTP

> Mail. Main value: **username enumeration** and occasionally open relay / version CVEs.
> Related: [[Service Enumeration Methodology]] · [[110-143 - POP3 and IMAP]] · [[Password Attacks MOC]]

## What it is
Simple Mail Transfer Protocol — sends mail between servers (25), submission (587), SMTPS (465). On a target,
its useful property is that it can be *tricked into confirming which users exist*, feeding every credential
attack downstream.

## First moves
```bash
nmap -p25,465,587 -sC -sV --script "smtp-commands,smtp-open-relay,smtp-enum-users" $IP
nc -nv $IP 25       # read the banner — names the mail software + sometimes the hostname
```
In the raw session, `EHLO x` lists supported verbs. Look for `VRFY`, `EXPN`.

## Username enumeration (the main event)
Three verbs, try in this order:
```
VRFY root            # 250/252 = exists, 550 = no
EXPN <list>          # expand a mailing list
RCPT TO:<user@dom>   # after MAIL FROM — server accepts/rejects based on existence
```
Automated:
```bash
smtp-user-enum -M VRFY -U /usr/share/seclists/Usernames/Names/names.txt -t $IP
smtp-user-enum -M RCPT -U users.txt -t $IP        # when VRFY is disabled
```
Confirmed usernames → spray/brute against SSH, SMB, POP3, the web login, everything. → [[Password Attacks MOC]]

## Other angles
- **Open relay** (`smtp-open-relay`) — lets you send mail as anyone. On CTF/OSCP this enables **phishing the
  box's users** if a client-side scenario exists (send a malicious link/attachment; a bot "clicks" it). Not
  common on OSCP but appears.
- **Version CVEs** — e.g. old **Exim** (CVE-2019-10149 "return of the wizard" RCE, and others). `searchsploit exim`.
  Exim RCEs are real footholds — always version-check the mail daemon.
- **Send mail to interact with a web app** — sometimes the intended flow is: sign up on the web app, the app
  emails you, and you read it via POP3/IMAP. → [[110-143 - POP3 and IMAP]]

## Manually sending a mail (for phishing / testing)
```bash
nc -nv $IP 25
HELO attacker
MAIL FROM:<admin@box.htb>
RCPT TO:<victim@box.htb>
DATA
Subject: hi
click http://<LHOST>/x
.
```
Or use `swaks` (much easier): `swaks --to victim@box.htb --from a@b --server $IP --body "http://LHOST/x"`.

## Pitfalls
- `VRFY` disabled → fall back to `RCPT TO`.
- Treating SMTP as a dead end — its username list often unlocks the *actual* foothold on another service.
