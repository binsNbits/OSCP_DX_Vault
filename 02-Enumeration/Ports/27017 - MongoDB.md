---
tags: [service]
---
# 27017 - MongoDB

> NoSQL document database. Ships with **no authentication** by default — if you can reach it, you usually just
> read every database, and app credentials frequently live inside.
> Related: [[Service Enumeration Methodology]] · [[Password Attacks MOC]] · [[Web MOC]]

## What it is
A document store (JSON-like "documents" in "collections" inside "databases"). Historically bound with **auth
disabled**, so reaching 27017 often means full read/write access as no user at all. The payoff is usually
**credentials for the web app** it backs (password hashes, API keys, session data) → reuse elsewhere.

## Connect and confirm access
```bash
nmap -p27017 -sV --script "mongodb-info,mongodb-databases" $IP
mongosh "mongodb://$IP:27017"        # modern client
mongo $IP                            # legacy client (older boxes)
```
If auth is off you'll get a shell straight away. If it demands auth, try creds found elsewhere:
```bash
mongosh "mongodb://user:pass@$IP:27017/admin"
```

## Loot the data
```javascript
show dbs                             // list databases
use <dbname>                         // pick the interesting one (often the app's DB)
show collections                     // tables
db.<collection>.find()               // dump documents
db.<collection>.find().pretty()      // readable
db.users.find()                      // creds/hashes VERY often live here
```
Harvest usernames + password hashes → [[Hash Cracking]] · [[Password Attacks MOC]]. Application secrets/API
keys here often unlock the web app or another service → [[Web MOC]].

## Write angle
Full access means you can also **modify** documents — e.g. flip an `isAdmin`/`role` field on your own user, or
overwrite a stored password hash, to escalate within the backing web app:
```javascript
db.users.updateOne({username:"me"}, {$set:{role:"admin"}})
```

## Version exploits  #rabbit-hole
- Old MongoDB versions have CVEs, but the real prize is nearly always **no-auth data access**, not a memory-corruption
  exploit. `searchsploit mongodb` for completeness, but check auth first.
- App-layer **NoSQL injection** (e.g. `{"$ne": null}` auth bypass) is a *web* attack against a Mongo-backed
  login — that lives in [[SQL Injection]]/web notes, not here, but keep it in mind when you see Mongo behind an app.

## Pitfalls
- Only reachable from localhost on many real configs → you may need a pivot/SSRF to hit 27017 → [[Pivoting MOC]].
- `show dbs` hiding the interesting DB behind auth even when connect succeeded — try known creds against `/admin`.
- Dumping `admin`/`local`/`config` and missing the actual **application** database (named after the app).
