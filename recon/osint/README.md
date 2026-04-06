# 🕵️ OSINT Techniques

## Overview

Open Source Intelligence (OSINT) gathers information about a target from publicly available sources — without directly interacting with target systems. This is always safe to do and often reveals critical leads.

---

## Domain & Infrastructure OSINT

```bash
# WHOIS lookup
whois target.com
whois 1.2.3.4

# DNS records
dig target.com ANY
dig target.com MX
dig target.com TXT   # SPF, DKIM, DMARC, verification tokens
dig target.com NS

# Reverse DNS / PTR
dig -x 1.2.3.4

# Zone transfer attempt
dig @ns1.target.com target.com AXFR

# Historical DNS (detect infrastructure changes)
# https://completedns.com/dns-history/
# https://viewdns.info/
```

---

## Email & Employees

```bash
# Hunter.io – find email addresses for a domain
# https://hunter.io/domain-search

# theHarvester – aggregate OSINT
theHarvester -d target.com -b all -l 500 -f results.html

# LinkedIn scraping (manual)
# Search: site:linkedin.com "Target Corp" "engineer"
# Search: site:linkedin.com "Target Corp" "security"

# Email pattern guessing
# Common patterns:
# firstname@target.com
# firstname.lastname@target.com
# f.lastname@target.com
# flastname@target.com

# Email verification
emailhippo.com, verify-email.org
```

---

## Breach Data

```bash
# HaveIBeenPwned API
curl "https://haveibeenpwned.com/api/v3/breachedaccount/email@target.com" \
  -H "hibp-api-key: YOUR_KEY"

# DeHashed – breach search engine (paid)
# https://www.dehashed.com/

# IntelX – search engines for leaked data
# https://intelx.io/

# Pastebin / pastejacking
site:pastebin.com "target.com"
site:paste.ee "target.com"
```

---

## Company OSINT

```bash
# Crunchbase – funding, acquisitions, subsidiaries
# https://www.crunchbase.com/organization/targetcorp

# BGP.he.net – ASN, IP ranges, routing
# https://bgp.he.net/

# ARIN / RIPE / APNIC – IP ownership lookup
whois -h whois.arin.net 1.2.3.4

# LinkedIn company page
# Look for: employee count, office locations, tech stack mentions

# Job postings – reveal tech stack
site:linkedin.com/jobs "Target Corp" "AWS"
site:indeed.com "Target Corp" "Kubernetes"
# "We use Django/React/PostgreSQL/AWS" → attack surface!

# Glassdoor reviews
# "The company uses Jenkins for CI/CD"
```

---

## GitHub & Code OSINT

```bash
# See GitHub Dorks section for full notes
# Quick wins:
org:TargetCorp filename:.env
org:TargetCorp "api_key"

# Find repos mentioning the target
"target.com" in:file language:javascript
"target.com" in:file language:python

# Employee personal repos
# Find employees from LinkedIn → search their GitHub
```

---

## Web Archive & Cached Content

```bash
# Wayback Machine
curl "https://web.archive.org/cdx/search/cdx?url=*.target.com/*&output=text&collapse=urlkey"

# Google cached pages
cache:target.com/admin

# Bing cached
target.com site:cc.bingj.com
```

---

## Social Media OSINT

```bash
# Twitter / X
site:twitter.com "target.com"
# Search for: employees, incidents, tech stack, job postings

# Reddit
site:reddit.com "target.com"
# Bug bounty write-ups, user complaints, breach reports

# Facebook Pages
# Look for: events, locations, employee posts

# Instagram, TikTok
# Physical security, office layout, employee habits
```

---

## Shodan / Censys Intelligence

```bash
# See dedicated Shodan Dorks page for full details
ssl.cert.subject.cn:target.com

# Censys
censys search "target.com" --index certificates
```

---

## OSINT Frameworks

```bash
# Maltego – visual link analysis (GUI tool)
# SpiderFoot – automated OSINT
spiderfoot -s target.com -m all -o report.html

# recon-ng
recon-ng
marketplace install all
use recon/domains-hosts/hackertarget
set source target.com
run
```

---

## Checklist

- [ ] WHOIS + DNS records (MX, TXT, NS)
- [ ] theHarvester for emails and subdomains
- [ ] LinkedIn for employees + job postings (tech stack)
- [ ] GitHub for leaked code / credentials
- [ ] Wayback Machine for old endpoints and files
- [ ] Breached data searches (DeHashed, HaveIBeenPwned)
- [ ] Shodan/Censys for exposed infrastructure
- [ ] Crunchbase for acquisitions (expanded attack surface)
- [ ] Google dork for pastebin dumps

---

## References

- [OSINT Framework](https://osintframework.com/)
- [theHarvester](https://github.com/laramies/theHarvester)
- [SpiderFoot](https://github.com/smicallef/spiderfoot)
- [HackTricks - OSINT](https://book.hacktricks.xyz/generic-methodologies-and-resources/external-recon-methodology)
