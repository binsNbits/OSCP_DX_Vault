---
tags: [reference]
---
# Wordlists

> Which list for which job. On Kali, **SecLists** lives at `/usr/share/seclists/` (install: `sudo apt install
> seclists`). rockyou is at `/usr/share/wordlists/rockyou.txt` (gunzip it once).
> Related: [[Web Content Discovery]] · [[Hash Cracking]] · [[Online Brute Force]]

## Passwords (cracking & spraying)
| List | Path | Use |
|---|---|---|
| **rockyou** | `/usr/share/wordlists/rockyou.txt` | Default for [[Hash Cracking]] — 14M common passwords |
| top-100/1000/10000 | `seclists/Passwords/Common-Credentials/` | Fast spraying → [[Online Brute Force]] |
| Default creds | `seclists/Passwords/Default-Credentials/` | Appliances/services default logins |
| Leaked sets | `seclists/Passwords/Leaked-Databases/` | Bigger cracking runs |

## Rules (mutate a wordlist — big hit-rate boost) → [[Hash Cracking]]
| Rule | Path |
|---|---|
| best64 (start here) | `/usr/share/hashcat/rules/best64.rule` |
| rockyou-30000 | `/usr/share/hashcat/rules/rockyou-30000.rule` |
| d3ad0ne / dive (aggressive) | `/usr/share/hashcat/rules/` |

## Web content (directories & files) → [[Web Content Discovery]]
| List | Path | Use |
|---|---|---|
| directory-list-2.3-medium | `seclists/Discovery/Web-Content/directory-list-2.3-medium.txt` | General dir busting |
| raft-medium-directories | `seclists/Discovery/Web-Content/raft-medium-directories.txt` | Great default |
| raft-medium-files | `seclists/Discovery/Web-Content/raft-medium-files.txt` | File names |
| common.txt | `seclists/Discovery/Web-Content/common.txt` | Quick first pass |
| big.txt | `seclists/Discovery/Web-Content/big.txt` | "Go deeper" pass |
| per-tech (`CMS/`, API, etc.) | `seclists/Discovery/Web-Content/` | WordPress/Tomcat/etc. |

## Subdomains / vhosts → [[Virtual Hosts and Subdomains]]
| List | Path |
|---|---|
| subdomains-top1million-5000 | `seclists/Discovery/DNS/subdomains-top1million-5000.txt` |
| subdomains-top1million-110000 | `seclists/Discovery/DNS/subdomains-top1million-110000.txt` (deeper) |

## Usernames → [[AD Enumeration]] · [[25 - SMTP]]
| List | Path |
|---|---|
| names / common users | `seclists/Usernames/Names/names.txt`, `seclists/Usernames/top-usernames-shortlist.txt` |
| xato-net (large) | `seclists/Usernames/xato-net-10-million-usernames.txt` |

## Fuzzing payloads → [[Local and Remote File Inclusion]] · [[SQL Injection]]
| List | Path |
|---|---|
| LFI | `seclists/Fuzzing/LFI/` |
| SQLi | `seclists/Fuzzing/SQLi/` |
| XSS | `seclists/Fuzzing/XSS/` |

## Build TARGET-SPECIFIC lists (beats generic lists for custom passwords)
```bash
cewl -d 2 -m 5 -w cewl.txt http://box.htb                    # scrape words from the site
hashcat --stdout cewl.txt -r best64.rule > cewl-mutated.txt  # mutate them
username-anarchy -i names.txt                                 # generate user formats (jdoe, john.doe...)
```

## Choosing (a rule of thumb)
- Start **small/medium** (fast). Only escalate to `big.txt`/110k lists when the smaller ones fail — a bigger
  wordlist is a legitimate "enumerate deeper" move. → [[The Enumeration Mindset]]
- For box-specific passwords, **cewl + rules** beats blind rockyou.
- Match the list to the job (dir list for dirs, DNS list for vhosts) — mismatches waste time.
