# 🔌 API Discovery

## Overview

Many modern applications expose API endpoints beyond what the UI reveals. Discovering hidden APIs is often the fastest path to high-severity bugs — they frequently lack the same security controls as the main web application.

---

## Common API Paths to Check

```
/api
/api/v1
/api/v2
/api/v3
/api/v1.0
/v1
/v2
/graphql
/graphiql
/query
/rest
/service
/services
/ws
/websocket
/rpc
/json
/json-rpc
/xml
/swagger
/swagger-ui.html
/swagger-ui/
/openapi
/openapi.json
/api-docs
/api-docs.json
/api.json
/api.yaml
/__api__
/internal/api
```

---

## Swagger / OpenAPI Documentation Exposure

```bash
# Common Swagger endpoints
curl http://target.com/swagger-ui.html
curl http://target.com/swagger-ui/index.html
curl http://target.com/v3/api-docs
curl http://target.com/api-docs
curl http://target.com/openapi.json
curl http://target.com/openapi.yaml

# If found, import to Postman or Burp to test all endpoints
```

---

## JavaScript Analysis for Hidden APIs

```bash
# Download all JS files
cat urls.txt | grep "\.js$" | sort -u > js_files.txt

# Extract all API paths from JS
cat js_files.txt | while read url; do
  curl -sk "$url" | grep -oE '(\/api\/[a-zA-Z0-9/_-]+)' 
done | sort -u > api_paths.txt

# LinkFinder – automated endpoint extraction from JS
python3 linkfinder.py -i https://target.com -d -o cli

# Tool: JSParser  
python3 jsparser.py https://target.com
```

---

## URL Collection from Historical Sources

```bash
# gau – Get All URLs (Wayback, CommonCrawl, URLScan)
gau target.com --o historical_urls.txt

# waybackurls
echo target.com | waybackurls > wayback.txt

# Filter to API-looking URLs
cat historical_urls.txt | grep -E "(/api/|/v[0-9]+/|/rest/|/service/)" | sort -u
```

---

## Fuzzing API Endpoints

```bash
# ffuf – fuzz for hidden endpoints
ffuf -u "https://target.com/api/FUZZ" \
  -w /usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt \
  -mc 200,201,204,400,401,403 \
  -o api_fuzz.json

# ID fuzzing on known API endpoints
ffuf -u "https://target.com/api/v1/user/FUZZ" \
  -w <(seq 1 10000) \
  -mc 200

# Parameter fuzzing
ffuf -u "https://target.com/api/v1/search?FUZZ=test" \
  -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
  -mc 200,400
```

---

## Mobile App API Discovery

```bash
# Decompile APK (Android)
apktool d target.apk -o decompiled/

# Search for API endpoints in decompiled code
grep -r "api\|https://" decompiled/ --include="*.smali" | grep "const-string" | grep "http"

# Use jadx for Java-readable decompile
jadx -d decompiled_java/ target.apk
grep -r "https://" decompiled_java/ | grep -v ".gradle"

# iOS IPA
# Use objection or frida to dump runtime strings
# Or look in *.strings / *.plist files inside IPA
```

---

## API Version Enumeration

```bash
# Current version might be v3 but v1/v2 still accessible (with less security)
for v in v1 v2 v3 v4; do
  curl -I https://target.com/api/$v/ 2>/dev/null | head -5
done

# Or with ffuf
ffuf -u "https://target.com/api/FUZZ/" -w <(echo -e "v1\nv2\nv3\nv4\nv5\nbeta\nalpha\ntest\ndev\nstaging\ninternal")
```

---

## REST API Testing Points

```
GET    /api/v1/users          → List all users (info disclosure)
GET    /api/v1/users/{id}     → IDOR
POST   /api/v1/users          → Create user (registration bypass?)
PUT    /api/v1/users/{id}     → Mass assignment
DELETE /api/v1/users/{id}     → IDOR + privilege escalation
PATCH  /api/v1/users/{id}     → Partial update, mass assignment

HEAD   /api/v1/admin          → May return 200 even when GET is 403
OPTIONS /api/v1/admin         → Reveals allowed methods
```

---

## Checklist

- [ ] Check all common Swagger/OpenAPI documentation paths
- [ ] Extract API endpoints from all JavaScript files
- [ ] Collect historical URLs (gau, waybackurls)
- [ ] Fuzz for hidden endpoints with ffuf + API wordlist
- [ ] Enumerate API versions (v1, v2, beta, dev, internal)
- [ ] Analyze mobile app (APK/IPA) for hardcoded API endpoints
- [ ] Test all HTTP methods on discovered endpoints
- [ ] Look for unauthenticated access to API routes

---

## Resources

- [SecLists API Wordlists](https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content/api)
- [Assetnote API Wordlists](https://wordlists.assetnote.io/)
- [LinkFinder](https://github.com/GerbenJavado/LinkFinder)
- [gau](https://github.com/lc/gau)
- [HackTricks - API Pentesting](https://book.hacktricks.xyz/network-services-pentesting/pentesting-web/api-pentesting)
