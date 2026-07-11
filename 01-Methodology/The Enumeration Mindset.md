---
tags: [methodology, oscp-tip]
---
# The Enumeration Mindset

> Why "enumerate harder" is not a meme but the entire skill.
> Related: [[Methodology Overview]] · [[Service Enumeration Methodology]]

## The core belief

**Every box is solvable with the information present on the box.** The designers left a path. Your job is not
to invent an exploit — it is to *find the path they left*. That reframes "I'm stuck" from a dead end into a
search problem: the clue exists; you have not looked in the right place or read the right line yet.

This is why elite players look like they're "guessing" the answer. They aren't. They have internalised a
search order so complete that the answer falls out of it.

## Depth vs. breadth

Two failure modes:

- **Too broad, too shallow** — you `-sV` scan, glance at each port, and move on. You never actually *used* the
  service. You saw SMB but didn't list shares; saw HTTP but didn't fuzz directories; saw the login but didn't
  try `admin:admin`. Most beginners live here.
- **Too narrow, too deep** — you find one lead and grind it for 3 hours, ignoring the four other open ports.

The fix is a **two-pass sweep**:
1. **Breadth pass** — touch *every* service enough to produce a lead or rule it out. Produce the findings table.
2. **Depth pass** — take the highest-value lead and exhaust it completely before abandoning it.

## "Reading" output (the underrated skill)

Enumeration output is not decoration — it is the answer, usually hiding in plain sight. Train yourself to
extract these from *everything* you see:

| Look for | Where it hides | Why it matters |
|---|---|---|
| **Hostnames / domains** | SSL certs, HTTP redirects, SMB, LDAP, email addresses, page footers | Needed for vhost routing & AD. Add to `/etc/hosts`. |
| **Usernames** | PDF/doc metadata, `finger`, SMTP `VRFY`, web "team" pages, git commits, SNMP | Half of every credential attack. |
| **Software + exact version** | Banners, HTTP `Server`/`X-Powered-By` headers, login page footers, `README` | Turns a service into a CVE. |
| **Internal IPs / other hosts** | HTTP headers, config files, `arp`, comments | Reveals the pivot / next host. |
| **Credentials** | Config files, `.git`, backups (`.bak`, `~`), history files, comments | Directly usable, and reusable elsewhere. |
| **Interesting paths** | `robots.txt`, sitemaps, JS source, `Disallow` entries, error messages | Free directory hints. |

> Habit: whenever a tool prints output, ask **"what did this just tell me that I could act on?"** — not just
> "did it succeed?"

## Credential reuse: the force multiplier

Once you have *any* username or password, it is not one credential — it is a key you must try in **every lock**:
- Same creds on SSH, SMB, WinRM, RDP, the web login, the database, FTP.
- The web-app password as the Linux user password.
- The user's password as *another* user's password (people reuse; boxes model this).
- Passwords found on one host sprayed across the whole AD domain. → [[Password Attacks MOC]]

Keep a running `creds.txt` (`user:pass:where-found:where-it-works`). This single habit finds more footholds and
privescs than any tool.

## When genuinely stuck: escalate depth deliberately

Work this ladder, in order, before ever asking for a hint:
1. Re-run the **[[Methodology Overview|am-I-stuck checklist]]** honestly.
2. Re-scan: all TCP ports + UDP. New port = new game.
3. Go one level deeper on the most interesting service (fuzz more, bigger wordlist, add extensions).
4. Re-read *all* saved output slowly, hunting for the six things in the table above.
5. Take the creds/usernames you have and spray them at everything.
6. Walk away for 10 minutes. State-change beats staring. → [[Time Management and Exam Strategy]]

## The refinement loop (why this gets faster)

After each box, write down: *what was the actual path, and what signal should have pointed me there sooner?*
Fold that answer back into the relevant note's checklist. Over ~50 boxes your personal checklists become so
sharp that you recognise the path from the nmap output alone. **The notes are how the skill compounds.**
See [[Note-Taking and Reporting]].
