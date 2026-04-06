# 🧩 Browser Extensions for Bug Bounty

## Overview

The right browser extensions dramatically speed up reconnaissance, vulnerability testing, and HTTP analysis during bug bounty hunting.

---

## Essential Extensions

### Wappalyzer

```
Purpose: Identify technologies used by a website
Install: Chrome / Firefox extension stores

What it detects:
- CMS (WordPress, Drupal, Shopify)
- JavaScript frameworks (React, Angular, Vue)
- Backend languages (PHP, Python, Node.js)
- Web servers (Apache, Nginx, IIS)
- Analytics, CDNs, databases
- Security tools (WAFs, CAPTCHAs)

Why it matters:
→ Instantly shows you the attack surface
→ Point you to version-specific CVEs
→ Tell you which framework-specific tests to run
```

### FoxyProxy

```
Purpose: Quickly switch between HTTP proxies
Install: Chrome / Firefox extension stores

Setup:
1. Add Burp Suite proxy (127.0.0.1:8080)
2. Toggle with one click when you need to intercept
3. Set different proxies for different targets

Alternatives:
- Proxy SwitchyOmega (Chrome)
- Multi-Account Containers (Firefox, for session isolation)
```

### HackBar / HackBar Quantum

```
Purpose: Manual URL manipulation, encoding/decoding, POST body editing
Install: Firefox extension stores

Features:
- Quick XSS/SQLi payload injection
- URL encoding/decoding in browser
- POST request editing
- Hash generation (MD5, SHA1, SHA256)
- Base64 encode/decode

Note: Modern Burp Suite often supersedes this, 
but HackBar is faster for quick edits
```

### Cookie Editor

```
Purpose: View, edit, add, delete, export, import cookies
Install: Chrome / Firefox extension stores

Use cases:
- Edit session cookies to test auth bypass
- Export cookies for use in curl/sqlmap
- Test for cookie attribute vulnerabilities (HttpOnly, Secure, SameSite)
- Import other users' cookies (for IDOR testing with 2 accounts)
```

### DotGit

```
Purpose: Detect exposed .git directories
Install: Firefox extension store

What it does:
- Automatically checks if /.git directory is accessible on every page you visit
- Shows red alert icon when .git is found
- .git exposure = full source code access

How to exploit:
→ Download with: git-dumper http://target.com/.git/ output_dir/
```

### Open Multiple URLs

```
Purpose: Open a list of URLs in new tabs simultaneously
Install: Chrome / Firefox stores

Use case in BB:
- Paste a list of live subdomains
- Open all at once for quick visual review
- Works great after httpx enumeration
```

### uBlock Origin

```
Purpose: Ad blocker (but useful for security)
Install: Standard ad blocker

BB use:
- Filter noise from analytics/tracking while analyzing JS
- Block ads that clutter target UI screenshots
- Can be used to block CSP headers temporarily
```

---

## Useful for Analysis

### JSON Formatter / Viewer

```
Purpose: Pretty-print JSON responses in browser
Install: "JSON Viewer" or "JSON Formatter" chrome extensions

Why useful:
- API responses often return raw compact JSON
- Makes it much easier to spot fields, IDs, and sensitive data
```

### Retire.js

```
Purpose: Detect vulnerable JavaScript libraries in the browser
Install: Chrome / Firefox extension

What it finds:
- jQuery < 3.x (XSS, prototype pollution)
- Angular 1.x (various CVEs)
- Bootstrap < 3.4.1
- Backbone.js vulnerabilities
- Many more

Shows: Red icon with number of vulnerable libraries detected
```

### HTTP Headers Extension (ModHeader / Header Editor)

```
Purpose: Add, modify, or remove HTTP request headers automatically

BB use cases:
- Automatically add X-Forwarded-For: 127.0.0.1 to all requests
- Add custom API keys for authenticated testing
- Test CORS by adding Origin header
- Bypass IP-based rate limits
```

---

## Firefox Multi-Account Containers

```
Purpose: Isolate cookies per container (like having multiple browsers)
Install: Mozilla signed extension

BB use:
- Container 1: Your attacker account
- Container 2: Victim account
- Container 3: Admin account (test IDOR without mixing sessions)
- Container 4: Personal browsing (don't mix!)
```

---

## Checklist

- [ ] Wappalyzer installed and active
- [ ] FoxyProxy configured with Burp Suite profile
- [ ] Cookie Editor installed for session manipulation
- [ ] DotGit installed to catch .git exposures passively
- [ ] Retire.js to spot vulnerable JS libraries
- [ ] JSON Formatter for API response readability
- [ ] Firefox containers to manage multiple test accounts

---

## References

- [Wappalyzer](https://www.wappalyzer.com/)
- [FoxyProxy](https://getfoxyproxy.org/)
- [Retire.js](https://retirejs.github.io/retire.js/)
- [DotGit](https://github.com/davtur19/DotGit)
- [git-dumper](https://github.com/arthaud/git-dumper)
