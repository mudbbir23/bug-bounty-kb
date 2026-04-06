# ⚛️ Nuclei Templates Guide

## Overview

Nuclei is a fast, template-based vulnerability scanner. It can scan thousands of hosts for known CVEs, misconfigurations, and exposed panels in minutes.

---

## Installation

```bash
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest

# Update templates
nuclei -update-templates

# Update nuclei itself
nuclei -update
```

---

## Basic Usage

```bash
# Scan a single target
nuclei -u https://target.com

# Scan with specific template category
nuclei -u https://target.com -t cves/
nuclei -u https://target.com -t exposures/
nuclei -u https://target.com -t misconfiguration/
nuclei -u https://target.com -t technologies/
nuclei -u https://target.com -t default-logins/

# Scan a list of URLs
nuclei -l urls.txt -t cves/ -o results.txt

# Multiple template directories
nuclei -u https://target.com -t cves/ -t exposures/ -t misconfiguration/
```

---

## Template Tags & Severity Filtering

```bash
# Filter by severity
nuclei -u https://target.com -severity critical,high

# Filter by tag
nuclei -u https://target.com -tags sqli
nuclei -u https://target.com -tags xss
nuclei -u https://target.com -tags ssrf
nuclei -u https://target.com -tags lfi
nuclei -u https://target.com -tags rce
nuclei -u https://target.com -tags exposed-panel
nuclei -u https://target.com -tags default-login
nuclei -u https://target.com -tags takeover
nuclei -u https://target.com -tags wordpress
nuclei -u https://target.com -tags jenkins
nuclei -u https://target.com -tags jira

# By CVE year
nuclei -u https://target.com -t cves/2024/
nuclei -u https://target.com -t cves/2023/
```

---

## Useful Community Templates

```bash
# Nuclei templates (official)
~/.local/nuclei-templates/

# Key directories:
cves/                    # CVE-based templates
exposures/               # Exposed files / panels
misconfiguration/        # Misconfigs
default-logins/          # Default credentials
technologies/            # Technology detection
takeovers/               # Subdomain takeover
network/                 # Port / network checks
dns/                     # DNS issues
```

---

## Custom Template Writing

```yaml
id: custom-api-key-exposure

info:
  name: Custom API Key in Response
  author: yourname
  severity: high
  description: Detects API keys in HTTP responses
  tags: exposure,api-key

http:
  - method: GET
    path:
      - "{{BaseURL}}"

    matchers-condition: and
    matchers:
      - type: status
        status:
          - 200

      - type: regex
        regex:
          - "(?i)(api_key|api-key|apikey)[\"\\s:=]+[\"']?[a-zA-Z0-9_\\-]{20,}"
        part: body
```

```bash
# Run custom template
nuclei -u https://target.com -t custom-api-key-exposure.yaml
```

---

## Advanced Options

```bash
# Authenticated scan (with cookie)
nuclei -u https://target.com -H "Cookie: session=YOUR_TOKEN"

# Rate limiting
nuclei -u https://target.com -rate-limit 50

# Concurrency
nuclei -u https://target.com -c 25   # parallel requests per template
nuclei -u https://target.com -bs 5   # templates in bulk

# Output format
nuclei -u https://target.com -o results.txt
nuclei -u https://target.com -json -o results.json

# Silent mode (only show findings)
nuclei -u https://target.com -silent

# No banner mode
nuclei -u https://target.com -no-color

# Proxy through Burp
nuclei -u https://target.com -proxy http://127.0.0.1:8080
```

---

## Recon Integration Workflow

```bash
# Full recon pipeline:
subfinder -d target.com | \
  httpx -silent | \
  nuclei -t cves/ -t exposures/ -t misconfiguration/ \
         -severity critical,high \
         -o nuclei_findings.txt
```

---

## Checklist

- [ ] Update templates before every engagement (`nuclei -update-templates`)
- [ ] Run CVE templates on all live hosts
- [ ] Run exposure templates to find leaked files / panels
- [ ] Run misconfiguration templates
- [ ] Run default-login templates
- [ ] Run takeover templates on all subdomains
- [ ] Write custom templates for specific application patterns

---

## References

- [Nuclei GitHub](https://github.com/projectdiscovery/nuclei)
- [Nuclei Templates](https://github.com/projectdiscovery/nuclei-templates)
- [Template Writing Guide](https://docs.projectdiscovery.io/templates/introduction)
- [Community Templates](https://cloud.projectdiscovery.io/public/templates)
