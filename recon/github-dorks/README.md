# 🐙 GitHub Dorks

## Overview

GitHub's search engine can be used to find leaked secrets, API keys, credentials, and internal code in public repositories. This is often the highest-value recon step.

---

## Common Exposed Secrets

```
# API Keys
org:TARGET "api_key"
org:TARGET "api_secret"
org:TARGET "apikey"

# Passwords
org:TARGET "password"
org:TARGET "passwd"
org:TARGET "DB_PASS"

# AWS Credentials
org:TARGET "AKID"
org:TARGET "aws_access_key_id"
org:TARGET "aws_secret_access_key"

# SSH Keys
org:TARGET "BEGIN RSA PRIVATE KEY"
org:TARGET "BEGIN OPENSSH PRIVATE KEY"
org:TARGET "BEGIN DSA PRIVATE KEY"
org:TARGET "BEGIN EC PRIVATE KEY"

# Tokens
org:TARGET "token"
org:TARGET "secret_token"
org:TARGET "authorization: Bearer"
```

---

## Configuration & Environment Files

```
org:TARGET filename:.env
org:TARGET filename:.env.local
org:TARGET filename:.env.production
org:TARGET filename:config.yml
org:TARGET filename:database.yml
org:TARGET filename:secrets.yml
org:TARGET filename:application.properties
org:TARGET filename:.npmrc _auth
org:TARGET filename:docker-compose.yml
```

---

## Cloud Provider Credentials

```
# AWS
org:TARGET "aws_access_key_id" "aws_secret_access_key"
org:TARGET filename:.aws/credentials

# GCP
org:TARGET filename:service_account.json
org:TARGET "type: service_account"
org:TARGET "client_secret"

# Azure
org:TARGET "AZURE_CLIENT_SECRET"
org:TARGET "connectionString" "AccountKey="
```

---

## Database & Internal Access

```
org:TARGET "jdbc:mysql"
org:TARGET "mongodb://user:password"
org:TARGET "postgres://user:password"
org:TARGET "redis://user:password"
org:TARGET "password" filename:database.php
org:TARGET "DB_PASSWORD" filename:.env
```

---

## Endpoint & Internal URL Discovery

```
org:TARGET "internal.target.com"
org:TARGET "staging.target.com"
org:TARGET "http://10." OR "http://192.168." OR "http://172."
org:TARGET "localhost" filename:config
```

---

## By File Extension

```
org:TARGET extension:pem
org:TARGET extension:key
org:TARGET extension:p12
org:TARGET extension:pfx
org:TARGET extension:jks
org:TARGET extension:pkcs12
org:TARGET extension:sql
org:TARGET extension:log "password"
```

---

## GitHub Search Operators

| Operator | Description |
|---|---|
| `org:TARGET` | Search within org's public repos |
| `user:USERNAME` | Search user's repos |
| `filename:FILE` | Specific filename |
| `extension:EXT` | File extension |
| `language:LANG` | Programming language |
| `in:file` | Search file content |
| `in:path` | Search file path |
| `repo:OWNER/REPO` | Specific repo |

---

## Automated Tools

```bash
# truffleHog – Finds secrets in git history
trufflehog github --org=TARGET --only-verified

# Gitleaks – Audit git history
gitleaks detect --source .
gitleaks detect --repo-url https://github.com/TARGET/repo.git

# gitrob – Recon GitHub org/users
gitrob analyze TARGET

# git-secrets – Prevent committing secrets
git-secrets --register-aws
git-secrets --scan

# github-search (API based)
python3 github-search.py -t YOUR_TOKEN -q "org:TARGET password" -o results.txt
```

---

## Manual Process

1. Create a GitHub account and log in
2. Search using the dorks above (URL-encoded if needed)
3. Sort by: "Recently indexed" to find fresh leaks
4. Click "Code" tab to search code content
5. Download or note findings immediately (they often get deleted fast)

---

## Checklist

- [ ] Search `org:TARGET` with common secret keywords
- [ ] Search for `.env` files
- [ ] Search for private key patterns
- [ ] Check issues and comments for exposed credentials
- [ ] Look at commit history of interesting repos
- [ ] Check `security.txt` for responsible disclosure info
- [ ] Search for the company name in third-party repos

---

## References

- [GitDorker](https://github.com/obheda12/GitDorker)
- [TruffleHog](https://github.com/trufflesecurity/trufflehog)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [GitHub Advanced Search](https://github.com/search/advanced)
