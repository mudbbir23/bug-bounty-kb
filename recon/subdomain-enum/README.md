# 🔎 Subdomain Enumeration

## Overview

Finding all subdomains of a target is critical. Hidden subdomains often run older software, dev environments, or have weaker security configurations.

---

## Passive Enumeration (No Direct Target Requests)

```bash
# Subfinder – aggregates multiple passive sources
subfinder -d target.com -o passive_subs.txt
subfinder -d target.com -all -recursive -o passive_subs.txt  # more thorough

# Amass passive mode
amass enum -passive -d target.com -o amass_passive.txt

# Certificate Transparency Logs (crt.sh)
curl -s "https://crt.sh/?q=%.target.com&output=json" \
  | jq -r '.[].name_value' \
  | sed 's/\*\.//g' \
  | sort -u > crt.txt

# DNSdumpster (web-based)
# https://dnsdumpster.com/

# Security Trails (web-based, requires account)
# https://securitytrails.com/

# VirusTotal
curl -s "https://www.virustotal.com/vtapi/v2/domain/report?apikey=API_KEY&domain=target.com" \
  | jq '.subdomains[]' -r

# Chaos (ProjectDiscovery) – pre-enumerated datasets
curl -s "https://chaos-data.projectdiscovery.io/index.json" \
  | grep target.com

# RapidDNS
curl -s "https://rapiddns.io/subdomain/target.com?full=1" \
  | grep '<td><a' | awk -F'">' '{print $2}' | awk -F'</a>' '{print $1}'
```

---

## Active Enumeration (DNS Brute-Force)

```bash
# PureDNS – fast, handles wildcard filtering
puredns bruteforce ~/wordlists/subdomains-top1million.txt target.com \
  -r resolvers.txt -o active_subs.txt

# Shuffledns
shuffledns -d target.com -w wordlist.txt -r resolvers.txt -o shuffle_subs.txt

# Amass active (slower but thorough)
amass enum -active -d target.com -brute -w all.txt -o amass_active.txt

# dnsx – DNS probe
cat subs.txt | dnsx -a -aaaa -cname -mx -ns -o dns_results.txt
```

---

## Web-Based Tools

```bash
# httpx – probe for live HTTP services with status codes
cat all_subs.txt | httpx -status-code -title -tech-detect -o live.txt

# Filter by status code
cat live.txt | grep "\[200\]"
cat live.txt | grep "\[403\]"   # interesting hidden resources
```

---

## Screenshot All Live Subdomains

```bash
# aquatone
cat live.txt | aquatone -out ./aquatone_report/

# eyewitness
eyewitness --web -f live.txt --no-prompt
```

---

## Recursive Enumeration

```bash
# Find subs of subs (e.g. admin.dev.target.com)
subfinder -d target.com | subfinder -dL -   # pipe back in
amass enum -passive -d target.com -recursive
```

---

## ASN → IP → Reverse DNS

```bash
# Find ASN for org
amass intel -org "Target Corp"

# Get IPs from ASN
amass intel -asn 12345 -o asn_ips.txt

# Reverse DNS all IPs
cat asn_ips.txt | dnsx -ptr -resp -o ptr_results.txt
```

---

## Wordlists for Brute-Force

```
~/wordlists/
├── subdomains-top1million-5000.txt    (fast)
├── subdomains-top1million-110000.txt  (standard)
├── all.txt                            (huge, from Assetnote)
└── best-dns-wordlist.txt              (Assetnote curated)

# Download
wget https://wordlists.assetnote.io/data/manual/best-dns-wordlist.txt
```

---

## Automation One-Liner

```bash
TARGET=target.com
subfinder -d $TARGET -all -silent | \
  dnsx -silent | \
  httpx -silent -status-code -title > ${TARGET}_live.txt
```

---

## Checklist

- [ ] Run subfinder with all sources enabled
- [ ] Run amass passive
- [ ] Query crt.sh for certificate transparency
- [ ] DNS brute-force with puredns + wordlist
- [ ] Probe live hosts with httpx
- [ ] Screenshot all live hosts with aquatone
- [ ] Run nuclei takeover templates on all subdomains
- [ ] Perform recursive enumeration on interesting subdomains

---

## References

- [subfinder](https://github.com/projectdiscovery/subfinder)
- [amass](https://github.com/owasp-amass/amass)
- [puredns](https://github.com/d3mondev/puredns)
- [httpx](https://github.com/projectdiscovery/httpx)
- [Assetnote Wordlists](https://wordlists.assetnote.io/)
