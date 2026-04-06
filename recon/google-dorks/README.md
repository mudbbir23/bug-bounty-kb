# 🔍 Google Dorks

## Overview

Google Dorking (Google Hacking) uses advanced search operators to find sensitive information indexed by Google — exposed admin panels, files, login pages, and configuration data.

---

## Essential Operators

| Operator | Description | Example |
|---|---|---|
| `site:` | Restrict to specific domain | `site:target.com` |
| `inurl:` | Search in URL | `inurl:admin` |
| `intitle:` | Search in page title | `intitle:"Index of"` |
| `intext:` | Search in body text | `intext:"DB_PASSWORD"` |
| `filetype:` | Filter by file type | `filetype:sql` |
| `ext:` | Filter by extension | `ext:env` |
| `cache:` | View cached version | `cache:target.com` |
| `-` | Exclude term | `site:target.com -www` |
| `"` | Exact phrase | `"Authorization: Bearer"` |
| `OR` | Either term | `admin OR login` |
| `*` | Wildcard | `intitle:"* password"` |

---

## Admin Panels & Login Pages

```
site:target.com inurl:admin
site:target.com inurl:login
site:target.com intitle:"admin panel"
site:target.com inurl:wp-admin
site:target.com inurl:phpmyadmin
site:target.com intext:"Powered by" inurl:admin
site:target.com inurl:/dashboard
site:target.com inurl:control-panel
site:target.com intitle:"Login" inurl:manage
```

---

## Exposed Configuration & Sensitive Files

```
# Environment files
site:target.com ext:env
site:target.com filetype:env "DB_PASSWORD"
site:target.com "DB_HOST" filetype:env

# Config files
site:target.com ext:xml | ext:conf | ext:cnf | ext:reg | ext:inf | ext:rdp

# Logs
site:target.com ext:log
site:target.com filetype:log "error"

# Backup files
site:target.com ext:bak | ext:backup | ext:old | ext:orig | ext:swp

# Database files  
site:target.com ext:sql
site:target.com ext:db | ext:sqlite | ext:sqlite3
```

---

## Source Code & Credentials

```
site:target.com "password" filetype:txt
site:target.com inurl:config filetype:php
site:target.com "aws_access_key_id"
site:target.com "BEGIN RSA PRIVATE KEY"
site:target.com intext:"api_key"
site:target.com "smtp_password"
```

---

## Directory Listings

```
intitle:"index of" site:target.com
intitle:"Index of /" site:target.com
inurl:/files/ site:target.com
intext:"Parent Directory" site:target.com
```

---

## Subdomains Discovery

```
site:*.target.com
site:*.*.target.com
site:target.com -www
```

---

## Vulnerable Parameters (SQLi, XSS, LFI)

```
site:target.com inurl:"id="
site:target.com inurl:"page="
site:target.com inurl:"file="
site:target.com inurl:"path="
site:target.com inurl:"include="
site:target.com inurl:"cmd="
site:target.com inurl:".php?id="
```

---

## Specific Technology Dorks

```
# WordPress
site:target.com inurl:wp-content
site:target.com inurl:wp-includes
inurl:"/wp-json/wp/v2/users" site:target.com

# Jenkins
intitle:"Dashboard [Jenkins]" site:target.com
inurl:"/script" site:target.com intitle:Jenkins

# phpMyAdmin
inurl:phpmyadmin site:target.com
intitle:"phpMyAdmin" site:target.com

# Jira
inurl:JIRA site:target.com
intitle:"Jira" site:target.com

# Kibana / Elasticsearch
intitle:"Kibana" site:target.com
inurl:/_cat/indices site:target.com

# Grafana
intitle:"Grafana" site:target.com

# Exposed .git
inurl:"/.git" site:target.com
intitle:"index of /.git" site:target.com
```

---

## API Endpoints

```
site:target.com inurl:/api/
site:target.com inurl:/api/v1/
site:target.com inurl:/api/v2/
site:target.com inurl:swagger
site:target.com inurl:api-docs
site:target.com inurl:openapi
```

---

## Bug Bounty Program Discovery

```
"bugbounty" OR "bug bounty" OR "responsible disclosure" site:target.com
inurl:security.txt site:target.com
inurl:/.well-known/security.txt site:target.com
```

---

## Resources

- [Google Hacking Database (GHDB)](https://www.exploit-db.com/google-hacking-database)
- [GooFuzz](https://github.com/m3n0sd0n4ld/GooFuzz)
- [DorkSearch](https://dorksearch.com/)
- [Pentest-Tools Google Hacking](https://pentest-tools.com/information-gathering/google-hacking)
