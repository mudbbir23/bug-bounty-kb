# 🌐 Subdomain Enumeration Tools

## Overview

This page covers the major subdomain enumeration tools in detail. For methodology, see [recon/subdomain-enum](../../recon/subdomain-enum/README.md).

---

## Subfinder

```bash
# Install
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest

# Basic usage
subfinder -d target.com

# With all sources (requires API keys for some)
subfinder -d target.com -all

# Recursive enumeration
subfinder -d target.com -recursive

# Multiple domains
subfinder -dL domains.txt

# API keys config (~/.config/subfinder/provider-config.yaml)
# Add keys for: Shodan, SecurityTrails, CertSpotter, etc.

# Output to file
subfinder -d target.com -o subs.txt -silent
```

---

## Amass

```bash
# Install
go install github.com/owasp-amass/amass/v4/...@latest

# Passive enumeration (no direct target interaction)
amass enum -passive -d target.com

# Active enumeration (more thorough)
amass enum -active -d target.com

# Brute-force with wordlist
amass enum -brute -d target.com -w /usr/share/wordlists/all.txt

# ASN-based discovery
amass intel -asn 12345 -o ips.txt

# Org name → ASN → IPs
amass intel -org "Target Corp"

# Visualize results
amass viz -d3 -o amass_viz.html

# Track changes over time (important for bug bounty)
amass db -names -d target.com   # after initial run
```

---

## PureDNS

Fast DNS resolver with wildcard filtering:

```bash
# Install
go install github.com/d3mondev/puredns/v2@latest

# Brute-force
puredns bruteforce wordlist.txt target.com \
  -r resolvers.txt \
  -o found_subs.txt

# Resolve a list of subdomains
puredns resolve subs.txt -r resolvers.txt -o resolved.txt

# Get resolvers list
curl -s https://raw.githubusercontent.com/trickest/resolvers/main/resolvers.txt -o resolvers.txt
```

---

## dnsx

DNS toolkit for bulk operations:

```bash
# Install
go install github.com/projectdiscovery/dnsx/cmd/dnsx@latest

# Resolve list of subdomains (filter live)
cat subs.txt | dnsx -silent

# Get all record types
cat subs.txt | dnsx -a -aaaa -cname -mx -ns -txt -resp

# PTR lookup (reverse DNS)
echo "1.2.3.4" | dnsx -ptr -resp

# Filter by CNAME (useful for takeover detection)
cat subs.txt | dnsx -cname -resp -only-resp
```

---

## Chaos (ProjectDiscovery)

Pre-enumerated subdomain datasets:

```bash
# Download Chaos dataset
curl -s https://chaos-data.projectdiscovery.io/index.json | \
  jq '.[] | select(.name == "target.com") | .URL' -r | \
  xargs curl -s | gunzip > chaos_subs.txt
```

---

## crt.sh (Certificate Transparency)

```bash
# Query via API
curl -s "https://crt.sh/?q=%.target.com&output=json" | \
  jq -r '.[].name_value' | \
  sed 's/\*\.//g' | \
  sort -u > crt_subs.txt

# One-liner with dedup
curl -s "https://crt.sh/?q=%.target.com&output=json" | \
  python3 -c "import sys,json; [print(e['name_value']) for e in json.load(sys.stdin)]" | \
  sed 's/\*\.//g' | sort -u
```

---

## httpx (Live Host Probing)

```bash
# Install
go install github.com/projectdiscovery/httpx/cmd/httpx@latest

# Probe all subdomains
cat all_subs.txt | httpx -status-code -title -tech-detect -o live.txt

# Filter by status code
cat all_subs.txt | httpx -mc 200

# Get response headers
cat all_subs.txt | httpx -include-response-header

# Screenshot (with headless Chrome)
cat all_subs.txt | httpx -screenshot -srd screenshots/
```

---

## Complete Recon Pipeline

```bash
TARGET="target.com"

# 1. Passive subdomain enum
subfinder -d $TARGET -all -silent > ${TARGET}_subs.txt
amass enum -passive -d $TARGET -silent >> ${TARGET}_subs.txt
curl -s "https://crt.sh/?q=%.${TARGET}&output=json" | \
  jq -r '.[].name_value' | sed 's/\*\.//g' >> ${TARGET}_subs.txt

# 2. Deduplicate
sort -u ${TARGET}_subs.txt -o ${TARGET}_subs.txt

# 3. DNS brute-force
puredns bruteforce ~/wordlists/subdomains.txt $TARGET \
  -r ~/resolvers.txt -q >> ${TARGET}_subs.txt

# 4. Final dedup + resolve
sort -u ${TARGET}_subs.txt | dnsx -silent | sort -u > ${TARGET}_resolved.txt

# 5. Probe live hosts
cat ${TARGET}_resolved.txt | httpx -status-code -title -silent -o ${TARGET}_live.txt

echo "[+] Done! Found $(wc -l < ${TARGET}_live.txt) live hosts"
```

---

## References

- [subfinder](https://github.com/projectdiscovery/subfinder)
- [amass](https://github.com/owasp-amass/amass)
- [puredns](https://github.com/d3mondev/puredns)
- [dnsx](https://github.com/projectdiscovery/dnsx)
- [httpx](https://github.com/projectdiscovery/httpx)
- [Assetnote Wordlists](https://wordlists.assetnote.io/)
