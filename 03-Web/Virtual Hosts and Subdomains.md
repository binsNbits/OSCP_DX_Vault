---
tags: [web]
---
# Virtual Hosts and Subdomains

> One IP can serve many different websites, chosen by the `Host:` header. The real app is often invisible until
> you ask for the right hostname. Skipping this strands people on a "nothing here" landing page.
> Related: [[Web MOC]] · [[Web Content Discovery]] · [[53 - DNS]]

## Why this exists
HTTP requests carry a `Host:` header. A single web server uses it to decide *which site* to serve
("name-based virtual hosting"). So `http://10.10.10.5` might show a default Apache page, while the same server
serves a full app when the request says `Host: dev.box.htb`. Your browser sends the hostname you typed — if you
only ever type the IP, you only ever see the default vhost.

## Step 1 — get a base domain
You need a domain to fuzz subdomains of. Find it in: SSL cert CN/SAN, an HTTP redirect (`Location:` to
`box.htb`), the page footer, email addresses, SMB/LDAP, nmap `-sC`. Once found, add it to `/etc/hosts`:
```bash
echo "$IP  box.htb" | sudo tee -a /etc/hosts
```
Now browse `http://box.htb` — often already different from the IP.

## Step 2 — vhost fuzzing (discover more hostnames on the same IP)
Fuzz the `Host:` header and watch for responses that differ from the default:
```bash
ffuf -u http://$IP -H "Host: FUZZ.box.htb" \
     -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -fs <default-size>
```
- `-fs <default-size>` = filter out the default page's byte size, so only *different* vhosts show. Get the
  default size first with `curl -s http://$IP | wc -c`, or use `-ac`.
- `gobuster vhost -u http://box.htb -w <list> --append-domain` does the same.

For every hit, add `<found>.box.htb` to `/etc/hosts`, then **run full content discovery on it** — each vhost is
a fresh app. → [[Web Content Discovery]]

## Step 3 — DNS subdomain enum (if DNS is present)
Different from vhost fuzzing: this queries the DNS server for real records.
```bash
gobuster dns -d box.htb -r $IP -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
dnsenum --dnsserver $IP box.htb
```
And always try a zone transfer — it dumps *all* names at once. → [[53 - DNS]]

## Subdomain vs. vhost — the distinction
- **DNS subdomain** = a real DNS record (`dev.box.htb → 10.10.10.6`). Found via DNS queries.
- **Virtual host** = a `Host:` value the *web server* recognises, which may have **no DNS record at all**
  (only discoverable by fuzzing the header). This is why vhost fuzzing finds things DNS enum misses.

Fuzz **both**. Many HTB footholds are on an internal-only vhost with no DNS record.

## Pitfalls  #rabbit-hole
- Declaring a box "empty" because the IP shows a default page — you never fuzzed vhosts.
- Forgetting to add discovered hostnames to `/etc/hosts` → the browser/tools can't resolve them.
- Not re-running dir busting *on each vhost* — each is its own attack surface.
- Wrong `-fs` value → either all noise or all filtered; calibrate against the real default size.
