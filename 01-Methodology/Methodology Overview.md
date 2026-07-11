---
tags: [methodology, oscp-tip]
---
# Methodology Overview

> The master procedure. Everything else in the vault is a detail of one of these steps.
> Related: [[The Enumeration Mindset]] · [[Enumeration MOC]] · [[00-Home]]

## The one idea

Hacking a box is not about knowing a magic exploit. It is about **systematically converting unknowns into
knowns until the path is obvious.** 90% of "I'm stuck" is actually "I have not enumerated enough." The skilled
practitioner is not the one with more exploits memorised — it is the one who *refuses to guess* and instead
exhausts the attack surface methodically.

Read that again. On HTB and OSCP, being stuck almost always means one of:
1. There is a port/service/vhost/directory you have not looked at yet.
2. There is output in front of you that you read but did not *understand* (a version, a header, a hostname).
3. You found a credential/hint and did not try it *everywhere* it could apply (password reuse).

## The procedure (drive top-to-bottom, loop as needed)

### Phase 0 — Set up your workspace
- Make a per-box directory: `mkdir -p ~/htb/<box>/{nmap,loot,exploits,www}`.
- Set a target variable so you never fat-finger the IP: `export IP=10.10.10.5` (and put it in `/etc/hosts`
  with a hostname once you know one — see [[Enumeration MOC]]).
- Start a note. Timestamp it. Every command you run and every finding goes here. See [[Note-Taking and Reporting]].

### Phase 1 — Enumeration (find the attack surface)
1. **Port scan** — full TCP, then targeted service/version scan, then UDP top ports. → [[Nmap Deep Dive]]
2. **For each open port**, open its note and work the checklist. → [[Service Enumeration Methodology]]
3. **Web gets special treatment** — content discovery, vhosts, tech fingerprint. → [[Web MOC]]
4. Build a **findings table**: port → service → version → notes → leads.

> The output of Phase 1 is a *ranked list of leads*, not a single answer. Rank by:
> "how likely is this to give code execution / creds, and how cheap is it to try?"

### Phase 2 — Identify & Research (turn a service into an attack)
For each lead:
- Pin the **exact version**. "Apache" is useless; "Apache 2.4.49" is a CVE (path traversal / RCE).
- Search: `searchsploit <product> <version>`, then Google `<product> <version> exploit`, then
  vendor changelog / GitHub advisories. → [[Public Exploit Research]]
- Distinguish **default creds**, **known CVE**, **misconfiguration**, and **custom app logic bug**.
- **Read the exploit before running it.** Understand what it does. Many public PoCs are wrong, backdoored,
  or need edits (target IP, port, offset, LHOST). This is a hard OSCP rule and a good life rule.

### Phase 3 — Exploit (get code execution or credentials)
- Prefer the **least destructive, most reliable** path. On the exam, a manual exploit you understand beats a
  fragile one-shot you don't.
- Get a shell: set up your listener, deliver the payload, catch it. → [[Reverse and Bind Shells]]
- **Immediately stabilise** the shell (PTY upgrade) so you don't lose it to a stray Ctrl-C. → [[Shell Upgrade and TTY]]

### Phase 4 — Local enumeration (you are now the low-priv user)
- Who am I, what can I do, what is around me? Run the automated scripts *and* do the manual checks — automated
  tools miss things and you must be able to explain findings. → [[Linux PrivEsc MOC]] / [[Windows PrivEsc MOC]]
- **Loot as you go**: config files, history, creds, SSH keys, DB dumps. Every credential is a key that may fit
  another lock (this box's root, another service, another host). → [[Password Attacks MOC]]

### Phase 5 — Privilege escalation
- Same enumerate→identify→research→exploit loop, aimed at root/SYSTEM.
- Get proof (`id` / `whoami`, and the flag). Then screenshot for the report.

### Phase 6 — Post-exploitation / pivot
- Dump credentials and hashes. Reuse everywhere. → [[Password Attacks MOC]]
- If there is another subnet/host, set up a tunnel and go again. → [[Pivoting MOC]] / [[AD MOC]]

## The "am I stuck?" checklist (print this)

When you feel stuck, you are not allowed to say "I'm stuck" until every box is ticked:

- [ ] Did I scan **all 65535 TCP ports**, not just the top 1000?
- [ ] Did I scan **UDP** top ports? (SNMP/DNS/TFTP/IKE live here.)
- [ ] Did I run a **version scan (`-sV`) and default scripts (`-sC`)** on every open port?
- [ ] For every web port, did I do **content discovery** (dirs *and* files with extensions)?
- [ ] Did I check for **virtual hosts** (add the hostname to `/etc/hosts`, fuzz `Host:` header)?
- [ ] Did I actually **read the source** of every web page (HTML comments, JS files, `robots.txt`)?
- [ ] Did I identify the **exact version** of every product and searchsploit/Google each?
- [ ] Did I try **default and weak credentials** on every login?
- [ ] Did I take every credential/username I found and try it on **every other service** (reuse)?
- [ ] Did I look at **non-standard ports** and read *what the banner actually says*, not what I assumed?
- [ ] Have I re-read the nmap output *slowly*? The answer is often already on screen.

If all boxes are ticked and you are still stuck, the problem is depth on one specific service — go deeper on the
most interesting one (usually web). See [[The Enumeration Mindset]].

## Anti-patterns (how people waste hours)

- **Exploit-first tunnel vision** — throwing Metasploit at a version before confirming that version. Enumerate first.
- **Ignoring the boring port** — the FTP with anonymous login, the SMB share you skimmed, the SNMP you didn't scan.
- **Not reading output** — the hostname in an SSL cert, the internal IP in an HTTP header, the username in a PDF's
  metadata. → [[The Enumeration Mindset]]
- **Rabbit-holing on one lead** — timeboxing matters. If a lead has eaten 45 min with no progress, note it and
  move to the next lead. Come back with fresh eyes. → [[Time Management and Exam Strategy]]
- **Not reusing credentials** — the #1 missed foothold/privesc on real boxes.
