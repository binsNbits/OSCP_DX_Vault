---
tags: [methodology, oscp-tip]
---
# Time Management and Exam Strategy

> The exam is a time-management test disguised as a hacking test.
> Related: [[Methodology Overview]] · [[Note-Taking and Reporting]]

## The current OSCP exam shape (know it, verify on Offsec's site)

- **23 hours 45 minutes** of hacking, then **24 hours** to submit the report.
- **100 points to pass = 70.** As of recent exam versions:
  - One **Active Directory set** worth **40 points** (a small domain: usually 3 chained hosts — you generally
    need the *whole* set for the 40; partial AD credit is limited). → [[AD MOC]]
  - Three **standalone** machines worth **20 points each** (10 for a low-priv foothold + 10 for root/SYSTEM).
- **Bonus points** for completing the pre-exam coursework exercises + a set number of lab machines — effectively
  a chunk of "free" points. Get them *before* exam day. Verify the current amount on your exam page.
- Metasploit is **restricted**: you may use it (auxiliary/exploit/post) on **only one** target of your choice
  for the whole exam. Everywhere else, manual. Practice manual.

> Numbers change between exam versions. Re-read the official exam guide the week before. This note is the
> *strategy*, which is stable even if the point split shifts.

## Point math → strategy

70 to pass. The most common winning line: **AD set (40) + one full standalone (20) + one foothold (10) = 70.**
That means:
- The AD set is not optional-feeling; 40 points is nearly your pass on its own. Practice AD until it's routine.
- You do **not** need to fully root everything. Footholds are worth 10 each — grabbing low-priv on all three
  standalones (30) plus the AD set (40) is a comfortable pass without a single privesc on the standalones.

## The 24-hour clock: a sane schedule

This is a template, not gospel — adapt to how the boxes feel.

1. **Hour 0:** Kick off a **full TCP `-p-` scan on every target simultaneously** in the background. While they
   run, start manually on the AD set (it's the most points and the most time-consuming).
2. **Hours 0–8:** Focus. Aim to land the **AD set (40)**. It has the highest points-per-box and rewards a
   practiced routine. If AD is genuinely not moving after a few hours, pivot to standalones and come back.
3. **Hours 8–16:** Work the three standalones. **Get footholds first across all of them**, then go back for
   privescs. A foothold on box B is worth more than a hard privesc on box A you're grinding.
4. **Hours 16–20:** Cleanup — finish privescs, chase the last points you need to cross 70.
5. **Hours 20–23:** **Stop hacking early. Verify all proofs and screenshots.** A rooted box with no screenshot
   is zero points. Re-take any proof shot that's missing the IP/`whoami`.
6. **Sleep**, then write the report in the 24-hour window with a clear head.

## Timeboxing (the discipline that saves the exam)

- **Per lead: ~30–45 min.** No progress? Write it in "loose ends," move to the next lead. Come back later.
- **Per box privesc: if a foothold is stuck for 60–90 min, move on.** The clock doesn't care how clever the
  vector is.
- Keep a **"leads to revisit" list.** Fresh eyes on hour 14 often crack what stumped you on hour 3.

## Reset rituals for when you're stuck

Being stuck is a *state*, and states are changeable:
- Re-run the **[[Methodology Overview|am-I-stuck checklist]]** — usually a port/vhost/reuse you skipped.
- **Walk away for 10 minutes.** Water, stretch, look out a window. This is not slacking; it's debugging your
  own head. More boxes are solved on the walk than at the keyboard.
- Re-read your own notes from the top, out loud. You'll spot the thing you glossed.
- Explain the box to a rubber duck / an imaginary person. Forces you to articulate what you *actually* know.

## Environment prep (do this the week before, not exam morning)

- Snapshot a known-good Kali VM. Test your VPN, your tools, your reverse-shell catch loop.
- Have your **[[Reverse Shell Cheatsheet]]**, **[[Tool Cheatsheets]]**, and **[[Wordlists]]** ready and tested.
- Pre-write a **box-note template** ([[Note-Taking and Reporting]]) so setup is copy-paste.
- Test screen recording / screenshot workflow. Know your capture hotkey cold.
- Charge everything. Have food/water at the desk. This is an endurance event.

## Mindset

The exam rewards **methodical, calm, well-rested** over **fast, clever, panicked**. Nobody roots everything.
You are farming *enough* points, not perfection. Trust the process in [[Methodology Overview]]; the process is
what you've been drilling for months.
