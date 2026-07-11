---
tags: [service]
---
# 110/995 - POP3, 143/993 - IMAP

> Mail *retrieval*. Value: read a user's mailbox once you have creds — mailboxes hold passwords, tickets,
> and are often the second half of a chain started at [[25 - SMTP]].
> Related: [[25 - SMTP]] · [[Password Attacks MOC]]

## What they are
- **POP3 (110 / 995 TLS)** — download-and-delete; simple.
- **IMAP (143 / 993 TLS)** — server-side folders; richer.

You rarely break *in* via these. They matter when you already have a **username + password** (found elsewhere,
or reused) and the mailbox contains the next clue.

## Enumerate
```bash
nmap -p110,143,993,995 -sC -sV $IP
nc -nv $IP 110         # banner names the mail server (Dovecot, etc.) → version CVEs
```

## Read a mailbox (POP3)
```bash
nc -nv $IP 110
USER bob
PASS password123
LIST            # list messages
RETR 1          # read message 1
```
Over TLS: `openssl s_client -connect $IP:995 -quiet` then the same commands.

## Read a mailbox (IMAP)
```bash
openssl s_client -connect $IP:993 -quiet
a login bob password123
a list "" "*"           # list folders
a select INBOX
a fetch 1 body[]        # read message 1
```
GUI alternative: point **Thunderbird / evolution** at the server with the creds — much easier to read threads.

## Why it's in a chain
Typical HTB flow:
1. SMTP user-enum → username. → [[25 - SMTP]]
2. Web app registration/reset emails the user; or you found a password.
3. Read the mailbox here → find a link, a temp password, a 2FA code, or an internal note with creds.
4. Use it on the web app / SSH. → [[Password Attacks MOC]]

## Pitfalls
- Assuming mail is a dead end — it's usually the *middle* of a chain, not the start.
- Version-check the daemon (old Dovecot/Cyrus have CVEs), but this is secondary to just reading the mail.
