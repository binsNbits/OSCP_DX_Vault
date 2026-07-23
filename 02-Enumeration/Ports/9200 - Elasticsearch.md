---
tags: [service]
---
# 9200 - Elasticsearch

> A search/analytics datastore with a plain **HTTP REST API**, usually unauthenticated. You read all indexed
> data with `curl`, and old versions hand you RCE.
> Related: [[Service Enumeration Methodology]] · [[Web MOC]] · [[Password Attacks MOC]] · [[Public Exploit Research]]

## What it is
Elasticsearch stores JSON documents in "indices" and exposes everything over an HTTP API on **9200** (9300 is
the internal cluster transport). Because it's just HTTP, you enumerate it with `curl` — no special client. Often
no auth, so all indexed data (which frequently includes app data, logs, and credentials) is readable.

## First moves — confirm and get the version
```bash
nmap -p9200 -sV $IP
curl -s http://$IP:9200/                     # banner: cluster name AND version number (note it — CVEs below)
curl -s http://$IP:9200/_cat/indices?v       # list every index (data stores)
```

## Read the data
```bash
curl -s "http://$IP:9200/_search?pretty"                 # dump across all indices
curl -s "http://$IP:9200/<index>/_search?pretty&size=100"  # everything in one index
curl -s "http://$IP:9200/<index>/_search?q=password&pretty" # keyword hunt
```
Comb results for credentials, hashes, tokens, internal hostnames → [[Hash Cracking]] · [[Password Attacks MOC]].

## RCE on old versions  #rabbit-hole
Version (from `/`) drives this — always check it:
- **CVE-2014-3120** — Groovy dynamic scripting RCE on Elasticsearch **< 1.2** (scripting on by default).
- **CVE-2015-1427** — Groovy sandbox bypass RCE on **1.3.0–1.3.7 / 1.4.0–1.4.2**.
Both have public PoCs that run OS commands via a crafted `_search` script query:
```bash
searchsploit elasticsearch
```
Read and adapt the PoC to your target → [[Public Exploit Research]] · [[Reverse and Bind Shells]].

## Authenticated instances
Newer builds (X-Pack/Security enabled) require creds. Reuse anything found elsewhere:
```bash
curl -s -u user:pass "http://$IP:9200/_cat/indices?v"
```
Kibana on 5601 is the usual web front-end for the same data → [[Web MOC]].

## Pitfalls
- Skipping it because "it's just port 9200" — it's an HTTP API; `curl /` and read the version immediately.
- Chasing the RCE CVE on a modern (7.x/8.x) build where it doesn't apply — the win there is **data**, not the exploit.
- Not paging results (`size=`) and missing documents beyond the default 10 returned.
