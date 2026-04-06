# 🔍 Reconnaissance Methodology

## Overview

Recon is the most critical phase of bug bounty hunting. Spending more time on reconnaissance leads to finding more unique, high-severity bugs that others miss.

---

## Phase 1: Scope Analysis

```bash
# Read the program policy
# Note: in-scope domains, out-of-scope domains, allowed/disallowed test types

# Common scope types
*.target.com          # Wildcard = all subdomains
api.target.com        # Specific subdomain
target.com            # Specific domain only
```

---

## Phase 2: Subdomain Enumeration

### Passive (No Direct Requests to Target)

```bash
# Certificate Transparency Logs
curl -s "https://crt.sh/?q=%.target.com&output=json" | jq '.[].name_value' | sort -u > crt.txt

# Subfinder
subfinder -d target.com -o subfinder.txt

# Amass passive
amass enum -passive -d target.com -o amass.txt

# ASN discovery  
amass intel -org "Target Corp" -asn

# BGP.he.net + Hurricane Electric
# Search: https://bgp.he.net/

# SecurityTrails (web)
# VirusTotal: https://www.virustotal.com/gui/domain/target.com/relations

# Merge and deduplicate
cat subfinder.txt amass.txt crt.txt | sort -u > all_subs.txt
```

### Active (Brute-Force DNS)

```bash
# PureDNS with wordlist
puredns bruteforce ~/wordlists/subdomains.txt target.com -o brute_subs.txt

# Amass active
amass enum -active -d target.com -brute -w ~/wordlists/all.txt

# Shuffledns
shuffledns -d target.com -w subdomain_list.txt -r resolvers.txt
```

---

## Phase 3: Live Host Probing

```bash
# httpx – probe for live HTTP/HTTPS services
cat all_subs.txt | httpx -o live_hosts.txt -status-code -title -tech-detect

# eyewitness – screenshot all live hosts
eyewitness --web -f live_hosts.txt --no-prompt

# aquatone – screenshot + HTML report
cat live_hosts.txt | aquatone -out aquatone_output/
```

---

## Phase 4: Port Scanning

```bash
# Fast masscan first
masscan -iL ips.txt -p0-65535 --rate=10000 -oL masscan.txt

# Then nmap for service details on found ports
nmap -sV -sC -iL live_ips.txt -p $(cat masscan.txt | awk '{print $3}' | sort -un | tr '\n' ',' | sed 's/,$/\n/') -oN nmap.txt
```

---

## Phase 5: URL & Endpoint Collection

```bash
# gau – Get all URLs from Wayback Machine, CommonCrawl, etc.
echo "target.com" | gau --o gau_urls.txt

# waybackurls
echo "target.com" | waybackurls > wayback.txt

# Katana – active crawler
katana -u https://target.com -d 5 -o katana_urls.txt

# Merge
cat gau_urls.txt wayback.txt katana_urls.txt | sort -u | uro > all_urls.txt  # uro deduplicates

# Extract parameters for fuzzing
cat all_urls.txt | grep "?" | sort -u > parameterized.txt
```

---

## Phase 6: JavaScript Analysis

```bash
# Find all JS files
cat all_urls.txt | grep "\.js$" > js_files.txt

# Download and search for secrets
cat js_files.txt | while read url; do curl -sk "$url" | grep -E "(api_key|secret|token|password|passwd|auth)"; done

# LinkFinder – extract endpoints from JS
python3 linkfinder.py -i https://target.com -o cli -d

# SecretFinder
python3 SecretFinder.py -i https://target.com/app.js -o cli
```

---

## Phase 7: OSINT & Google Dorking

```bash
# Google dorks (manual via browser)
site:target.com inurl:admin
site:target.com filetype:env
site:target.com filename:.git

# GitHub recon
org:target "api_key"
org:target "password"
org:target filename:.env

# Shodan
shodan search "hostname:target.com" --fields "ip_str,port,org"
```

---

## Phase 8: Technology Fingerprinting

```bash
# whatweb
whatweb http://target.com

# wappalyzer CLI
wappalyzer http://target.com

# Manual headers check
curl -I https://target.com
# Look for: X-Powered-By, Server, X-Generator, X-Framework
```

---

## Phase 9: Cloud Asset Enumeration

```bash
# S3 buckets
# Common patterns: target, target-dev, target-staging, target-backup, target-assets
# Use cloud_enum or s3scanner
python3 cloud_enum.py -k target.com

# Lazy S3
lazys3 target
```

---

## Recon Automation Script

```bash
#!/bin/bash
TARGET=$1

echo "[*] Starting recon for $TARGET"

# Subdomain enum
subfinder -d $TARGET -o ${TARGET}_subs.txt
amass enum -passive -d $TARGET >> ${TARGET}_subs.txt
sort -u ${TARGET}_subs.txt -o ${TARGET}_subs.txt

# Probe live hosts
httpx -l ${TARGET}_subs.txt -o ${TARGET}_live.txt -status-code -title

# Get all URLs
cat ${TARGET}_live.txt | gau --o ${TARGET}_urls.txt

# Port scan 
nmap -iL ${TARGET}_live.txt --top-ports 1000 -oN ${TARGET}_nmap.txt

echo "[+] Recon complete for $TARGET"
```

---

## Tools Reference

| Tool | Purpose | Install |
|---|---|---|
| subfinder | Passive subdomain enum | `go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest` |
| amass | Active/passive subdomain enum | `go install github.com/owasp-amass/amass/v4/...@latest` |
| httpx | HTTP probing | `go install github.com/projectdiscovery/httpx/cmd/httpx@latest` |
| nmap | Port scanning | `apt install nmap` |
| gau | URL discovery | `go install github.com/lc/gau/v2/cmd/gau@latest` |
| katana | Web crawler | `go install github.com/projectdiscovery/katana/cmd/katana@latest` |
| nuclei | Vulnerability scanning | `go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest` |
| ffuf | Fuzzing | `go install github.com/ffuf/ffuf/v2@latest` |
| dalfox | XSS scanner | `go install github.com/hahwul/dalfox/v2@latest` |
