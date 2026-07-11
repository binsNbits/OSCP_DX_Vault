# OSCP / HTB Methodology Vault

This is an [Obsidian](https://obsidian.md) vault: a folder of plain-text Markdown notes that link to each
other with `[[wikilinks]]`. It renders fine on GitHub too, but you get the most value inside Obsidian
(graph view, backlinks, quick-switcher, tags).

## Why this format

- **Portable & future-proof** — plain `.md` files. No lock-in. `git push` to GitHub for backup/versioning.
- **Interlinked** — the whole point of a methodology is *"when I see X, what are my options?"* Wikilinks turn
  that into one click. The [graph view](https://help.obsidian.md/Plugins/Graph+view) shows you the shape of
  your own knowledge and where the gaps are.
- **Grows with you** — every box you root should feed back into these notes. That feedback loop is the actual
  skill you are building; the notes are just where it accumulates.

## How to use it

1. Open this folder as a vault in Obsidian (`Open folder as vault`).
2. Start at [[00-Home]] — that is the master Map of Content (MOC).
3. During a box, drive from [[Methodology Overview]] → the port MOCs → the technique notes.
4. **After every box**, spend 10 minutes updating the relevant note with what was new/what tripped you up.
   Add a line to the note's "War stories / boxes" section. This is non-negotiable if you want the methodology
   to actually get faster over time.

## Recommended companion: spaced repetition

Obsidian holds the *reference* methodology. For raw recall speed (syntax, ports, "what does this error mean"),
export the atomic facts into [Anki](https://apps.ankiweb.net/). See [[Note-Taking and Reporting]] for the
Obsidian-vs-Anki division of labour. Short version: **Obsidian = understanding & procedure, Anki = recall.**

## Structure

| Folder | Contents |
|---|---|
| `01-Methodology` | The mental model, note-taking, exam strategy |
| `02-Enumeration` | Scanning + one note per port/service |
| `03-Web` | Every web attack class |
| `04-Foothold` | Shells, transfers, exploit research |
| `05-PrivEsc-Linux` | Linux local privilege escalation |
| `06-PrivEsc-Windows` | Windows local privilege escalation |
| `07-Active-Directory` | AD enumeration → domain dominance |
| `08-Pivoting` | Tunneling, port forwarding, proxying |
| `09-Password-Attacks` | Cracking, spraying, brute force |
| `99-Reference` | Cheatsheets & wordlists |

## Legal / scope note

Everything here is for **authorized** practice: Hack The Box, PG Practice, TryHackMe, your own lab, and the
OSCP exam. Do not point these tools at systems you do not own or have explicit written permission to test.
