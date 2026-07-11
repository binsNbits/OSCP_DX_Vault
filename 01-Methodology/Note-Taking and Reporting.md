---
tags: [methodology, oscp-tip]
---
# Note-Taking and Reporting

> How to document so the methodology compounds and so you pass the exam's reporting requirement.
> Related: [[Methodology Overview]] · [[Time Management and Exam Strategy]]

## Three layers of documentation (they do different jobs)

1. **This Obsidian vault = the methodology / reference.** Durable understanding: *why* a technique works, *when*
   to reach for it, the decision trees. You edit this between boxes, not during.
2. **Per-box working notes = the live log.** Everything you do on *this* box, timestamped, with commands and
   output. Throwaway-ish, but it becomes the raw material for the report and for updating the vault.
3. **Anki = recall drilling.** Atomic facts you need *fast* and *cold*: default ports, exact syntax, "what does
   this error mean", GTFOBins entries. See below.

Keep them separate. Mixing "live log" into your reference vault turns the reference into a swamp.

## Per-box working notes: what to capture

Use a tool that makes screenshots + text painless. Good options: **CherryTree**, **Obsidian (a `boxes/`
folder)**, **Sublime + a screenshots dir**, or **Joplin**. For the exam, capture *as you go* — reconstructing
proof afterward is how people fail the report.

Minimum per box:
- Target IP(s), hostname(s), date/time started.
- Full nmap output (paste it, don't summarise).
- Every finding with the command that produced it.
- **Every credential** in a running list: `user : pass : where-found : where-it-worked`.
- The exploitation steps *in enough detail to reproduce*. If you can't rerun it from your notes, it's not documented.
- **Proof screenshots**: `whoami`/`id` + `hostname` + `ip a` in the *same* screenshot as the flag. The OSCP
  report requires the local.txt/proof.txt contents *and* a shell showing the IP. Get in the habit now.

### A copy-paste box-note template

```markdown
# Box: <name>  IP: <ip>  Started: <date/time>

## Ports / services
| Port | Service | Version | Notes / leads |
|------|---------|---------|---------------|

## Web
- vhosts:
- dirs/files found:
- tech stack:

## Credentials found
| user | pass/hash | source | works on |
|------|-----------|--------|----------|

## Foothold
- vuln:
- exploit + exact steps:
- shell as: <user>

## PrivEsc
- vector:
- steps:
- root proof:

## Loose ends / rabbit holes (timeboxed out)
-
```

## Anki: what belongs there (and what doesn't)

Anki is for **recall under time pressure**, not understanding. Good cards:
- "Default port for WinRM?" → 5985/5986
- "GTFOBins: `find` as sudo → shell command?" → `sudo find . -exec /bin/sh \; -quit`
- "nmap: scan all TCP ports fast?" → `nmap -p- --min-rate 10000 <ip>`
- "SMB null session share list?" → `smbclient -L //<ip>/ -N`
- "What does `NT_STATUS_ACCOUNT_DISABLED` from crackmapexec mean?" → creds valid but account disabled

Bad Anki cards: whole procedures, decision trees, "how to approach a box." Those live in Obsidian because you
*reason* through them, you don't *recall* them.

> Rule of thumb: if the answer is a **single fact or one line of syntax**, it's an Anki card. If it's a **process
> or a judgement call**, it's an Obsidian note.

## Version control the vault

`git init` this vault and push to a **private** GitHub repo. Benefits: backup, history (see how your
methodology evolved), and access from anywhere. Never commit real client data or exam material — HTB practice
notes are fine, actual OSCP exam content is under NDA, keep it out of any repo.

```bash
git init && git add -A && git commit -m "notes"        # first time
git commit -am "box: <name> — new SMB technique"         # after each box
git push
```

## The exam report (know the requirement before exam day)

- Offsec provides a template (Markdown/Word). You submit a **PDF**.
- Every compromised host needs: how you found it, how you exploited it, **reproduction steps**, and the
  **local.txt/proof.txt** with a screenshot showing the shell + IP.
- You have **24 hours after the exam** to write it. Do NOT rely on that window to *discover* your steps — the
  report is a transcription job if your live notes are good, and a nightmare if they aren't.
- Do a **practice report** on a couple of HTB boxes before exam day so the format is muscle memory.

## The refinement discipline (the whole point)

After each box, before you close it: open the vault, find the note for the technique that was the key, and add
one concrete line to its "War stories / boxes" section — *what the signal was and what the move was.* This
10-minute habit is what turns 3 months of grinding into an actual, personal, fast methodology instead of 50
disconnected walkthroughs.
