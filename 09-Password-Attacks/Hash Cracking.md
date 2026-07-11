---
tags: [password, tool]
---
# Hash Cracking (offline)

> Identify a hash, pick the right mode, crack with hashcat/john. Offline = unlimited attempts, no lockout.
> Related: [[Password Attacks MOC]] · [[Kerberos Attacks]] · [[Wordlists]]

## Step 1 — identify the hash
```bash
hashid '<hash>'
hash-identifier
# or just recognise the shape (see table). Context matters more than the tool.
```
| Looks like | Type | hashcat `-m` | john `--format` |
|---|---|---|---|
| `$1$...` | md5crypt | 500 | md5crypt |
| `$6$...` | sha512crypt (/etc/shadow) | 1800 | sha512crypt |
| `$2y$...` / `$2b$` | bcrypt | 3200 | bcrypt |
| `$apr1$` | Apache md5 (htpasswd) | 1600 | — |
| 32 hex | raw MD5 / NTLM | 0 / 1000 | raw-md5 / nt |
| 40 hex | SHA1 | 100 | raw-sha1 |
| `aad3b435...:<32hex>` | LM:NTLM (pwdump) | 1000 (NT) | nt |
| `$krb5asrep$23$...` | AS-REP | 18200 | krb5asrep |
| `$krb5tgs$23$...` | Kerberoast (RC4) | 13100 | krb5tgs |
| `$krb5tgs$18$...` | Kerberoast (AES) | 19700 | — |
| `$DCC2$` / `$mscash2` | domain cached creds | 2100 | mscash2 |
| `$netntlmv2$` / Responder | NetNTLMv2 | 5600 | netntlmv2 |
| `{SSHA}` / base64 | LDAP SSHA | 111 | — |

## Step 2 — crack with hashcat (GPU, fast — the default)
```bash
hashcat -m <mode> hash.txt /usr/share/wordlists/rockyou.txt
hashcat -m 1800 shadow.hash rockyou.txt -r /usr/share/hashcat/rules/best64.rule    # with rules
hashcat -m 1000 nt.hash rockyou.txt --show          # show already-cracked
hashcat -m <mode> hash.txt -a 3 '?u?l?l?l?l?d?d?d'  # mask/brute a known pattern
```
- **Rules** (`-r best64.rule`, `-r rockyou-30000.rule`) mutate the wordlist (capitalisation, `!`, leetspeak,
  appended digits) — hugely increases hits on human passwords. Try `best64` first, then bigger rules.
- **Mask attack** (`-a 3`) when you know the *shape* (e.g. `Season+Year+!`): `?u`=upper `?l`=lower `?d`=digit
  `?s`=symbol.

## Or john the ripper (CPU, versatile, great "helper" tools)
```bash
john --format=<fmt> --wordlist=rockyou.txt hash.txt
john --show hash.txt
```
John ships the `*2john` converters that turn files into crackable hashes:
```bash
ssh2john id_rsa > h ; john --wordlist=rockyou.txt h        # SSH key passphrase → [[22 - SSH]]
zip2john file.zip > h ; john ... h                          # zip password
keepass2john db.kdbx > h ; john ... h                       # KeePass master password
office2john doc.docx > h                                    # Office docs
rar2john / pdf2john / gpg2john ...
```

## Linux /etc/shadow
Combine passwd+shadow, then crack:
```bash
unshadow passwd.txt shadow.txt > unshadowed.txt
john --wordlist=rockyou.txt unshadowed.txt        # or hashcat -m 1800 on the $6$ lines
```

## JWT / tokens → [[Authentication Attacks]]
```bash
hashcat -m 16500 jwt.txt rockyou.txt              # crack the HMAC secret, then re-sign
```

## Step 3 — after cracking
The cracked password is a **key** — apply the reuse doctrine everywhere. → [[Password Attacks MOC]]
And remember: for NT hashes, you often **don't need to crack** — just pass-the-hash. → [[Credential Access and Movement]]

## Pitfalls  #rabbit-hole
- Wrong `-m` mode → 0 results even with the right password in the list. Verify the hash type first.
- Cracking an NT hash you could pass. → [[Credential Access and Movement]]
- Only trying bare rockyou — add **rules** and a **cewl** wordlist for box-specific passwords. → [[Wordlists]]
- Kerberoast AES (`-m 19700`) is slow/often uncrackable — pivot to another vector rather than grinding.
