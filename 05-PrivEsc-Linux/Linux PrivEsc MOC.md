---
tags: [privesc-linux, methodology]
---
# Linux PrivEsc MOC

> You have a low-priv shell. Goal: root. Same loop as always — enumerate, identify, research, exploit — aimed
> locally.
> Related: [[Foothold MOC]] · [[Shell Upgrade and TTY]] · [[Password Attacks MOC]]

## Do this in order
```
1. Stabilise shell           → [[Shell Upgrade and TTY]]
2. Run automated enum + read it → [[Linux Enumeration]]  (linpeas, then verify by hand)
3. Work the checklist below, cheapest/most-common first
4. Exploit → root → id → grab proof.txt/root.txt → screenshot
```

## The checklist (roughly cheapest → deepest)

| # | Vector | Check | Note |
|---|---|---|---|
| 1 | **sudo -l** | Can you run *anything* as another user/root? | [[Sudo Exploitation]] |
| 2 | **SUID/SGID** | Unusual setuid binaries | [[SUID SGID and Capabilities]] |
| 3 | **Capabilities** | `getcap -r / 2>/dev/null` | [[SUID SGID and Capabilities]] |
| 4 | **Cron jobs** | Scheduled tasks you can influence | [[Cron Jobs]] |
| 5 | **Writable files** | Writable scripts run by root, `/etc/passwd`, PATH dirs | [[PATH and Wildcard Injection]] |
| 6 | **Credentials** | Configs, history, `.ssh`, DB creds, reuse | see below + [[Password Attacks MOC]] |
| 7 | **Internal services** | Something on 127.0.0.1 only (DB, admin) | [[Pivoting MOC]] |
| 8 | **Kernel / distro exploit** | Old kernel/sudo/pkexec version | [[Kernel Exploits]] |
| 9 | **Group membership** | `docker`, `lxd`, `disk`, `adm`, `video` | [[Sudo Exploitation]] (docker/lxd) |

## The "who am I / what's around me" baseline (run every time)
```bash
id; whoami; hostname
sudo -l                                   # #1 vector, always first
uname -a; cat /etc/os-release             # kernel + distro version → exploits
cat /etc/passwd                           # users with shells; who has a home
ls -la /home/*; ls -la /root 2>/dev/null
find / -perm -4000 -type f 2>/dev/null    # SUID
getcap -r / 2>/dev/null                   # capabilities
crontab -l; cat /etc/crontab; ls -la /etc/cron*     # cron
ps aux | grep -i root                     # root processes (feed pspy)
netstat -tulpn 2>/dev/null || ss -tulpn   # internal-only services
find / -writable -type d 2>/dev/null      # writable dirs
```

## The single most useful reflex: GTFOBins
For **any** binary you can run as root/another user (via sudo, SUID, or capabilities), check **GTFOBins**
(gtfobins.github.io). It lists the exact one-liner to abuse it — spawn a shell, read/write files, or escalate.
This turns "I can run `find`/`vim`/`tar`/`awk` as root" into instant root. Internalise the top entries.
→ [[Sudo Exploitation]] · [[SUID SGID and Capabilities]]

## Credential hunting (do this even if you have a vector — reuse!)
```bash
cat ~/.bash_history ~/.mysql_history 2>/dev/null
grep -rniE 'password|passwd|secret|api[_-]?key' /var/www /etc /opt /home 2>/dev/null
find / -name "*.conf" -o -name "*.config" -o -name ".env" 2>/dev/null
ls -la ~/.ssh /home/*/.ssh 2>/dev/null    # private keys
cat /var/www/**/config.php /var/www/**/wp-config.php 2>/dev/null   # DB creds
```
Every credential → try as *every* user (`su <user>`), and on other hosts/services. → [[Password Attacks MOC]]

## Automated helpers (run, but read output and verify manually)
- **linpeas.sh** — the standard; colour-coded, flags likely vectors. → [[Linux Enumeration]]
- **pspy64** — watch cron/root processes run in real time *without* root (catches hidden cron). → [[Cron Jobs]]
- **LinEnum.sh**, **linux-smart-enumeration (lse.sh)** — alternatives/second opinions.

## Mindset  #oscp-tip
Automated tools *suggest*; they don't *decide*. Read the output, understand *why* something is a vector, and
confirm it manually — the exam wants you to explain the path. Most Linux roots are **sudo, SUID, cron, or a
credential lying in a config file** — exhaust those before reaching for kernel exploits (which can crash the box).
