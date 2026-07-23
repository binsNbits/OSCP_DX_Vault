---
tags: [service]
---
# 22 - SSH

> Rarely the *entry* (you need creds/keys first), but the destination of every credential you find.
> Related: [[Service Enumeration Methodology]] · [[Password Attacks MOC]] · [[Shell Upgrade and TTY]] · [[23 - Telnet]]

## What it is
Encrypted remote shell + file transfer (scp/sftp). Modern SSH is hardened; you almost never break *in* via an
SSH bug. Instead SSH is where **credential/key reuse pays off**: you find a password or private key elsewhere on
the box/network, and SSH gives you a clean, stable shell.

## First moves
```bash
nmap -p22 -sC -sV $IP           # grabs version + host keys + auth methods
ssh $IP                          # see the banner; note the version
```
Note the **version** (`OpenSSH 7.x`) and the **allowed auth methods**. Some boxes leak usernames via banners.

## The main ways SSH becomes a foothold
1. **You found a password** anywhere (config, DB, reused) → `ssh user@$IP`. Try every user you've enumerated.
2. **You found a private key** (`id_rsa`, `id_ed25519`) on the box or a share:
   ```bash
   chmod 600 id_rsa
   ssh -i id_rsa user@$IP
   ```
   If the key is passphrase-protected, crack it:
   ```bash
   ssh2john id_rsa > hash ; john --wordlist=rockyou.txt hash
   ```
   → [[Password Attacks MOC]]
3. **You can write to a user's `~/.ssh/authorized_keys`** (via LFI, file write, NFS root-squash off, writable
   home) → drop *your* public key and log in. Classic privesc/foothold. → [[111 - RPCbind and NFS]]

## Username enumeration (situational)
- **CVE-2018-15473** (OpenSSH < 7.7) — user enumeration via malformed auth timing. Confirms which usernames
  exist. Useful but noisy; don't over-invest.

## Brute force — usually a rabbit hole  #rabbit-hole
```bash
hydra -l user -P rockyou.txt ssh://$IP -t 4
```
SSH brute is slow, often rate-limited, and rarely the intended path on OSCP/HTB. **Only** do it with a known
user + a strong reason to believe the password is weak/in rockyou. Prefer found creds.

## Once in
- Immediately check `sudo -l`, SUID, and the rest of [[Linux PrivEsc MOC]].
- If you only have a shell (not SSH) but find creds, pivoting to a real SSH session gives you a stable PTY.
  → [[Shell Upgrade and TTY]]

## Handy config for a weird/old server
Old boxes may need legacy algorithms your modern client refuses:
```bash
ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 -o HostKeyAlgorithms=+ssh-rsa user@$IP
```

## Pitfalls
- `id_rsa` with wrong perms → "unprotected private key" error; `chmod 600`.
- Not trying a found password across *all* known usernames.
- Sinking time into brute force instead of finding the intended credential.
