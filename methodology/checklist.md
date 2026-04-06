# 📋 Bug Bounty Engagement Checklist

## Phase 1: Scope & Setup

- [ ] Read the program policy carefully (in-scope vs out-of-scope)
- [ ] Set up isolated testing environment (VPN, separate browser profile)
- [ ] Create Burp Suite project for the target
- [ ] Set up note-taking (Obsidian, Notion, or markdown files)
- [ ] Configure Burp CA certificate in browser

---

## Phase 2: Reconnaissance

### Passive Recon
- [ ] Google dork for subdomains, sensitive files, admin panels
- [ ] Check Shodan, Censys, FOFA for internet-facing assets
- [ ] Search GitHub/GitLab for leaked credentials or source code
- [ ] Check `security.txt` at `/.well-known/security.txt`
- [ ] Review LinkedIn for employee names, tech stack
- [ ] Check Crunchbase, LinkedIn for acquisitions (expanded scope)
- [ ] Check Wayback Machine for historical endpoints

### Subdomain Enumeration
- [ ] Run `subfinder -d target.com`
- [ ] Run `amass enum -passive -d target.com`
- [ ] Check Certificate Transparency logs (`crt.sh`)
- [ ] DNS brute-force with `dnsx` or `puredns`
- [ ] Probe all subdomains for live hosts: `httpx -l subs.txt`

### Asset Discovery
- [ ] Port scan with `nmap` or `masscan`
- [ ] Check for S3 buckets: `s3scanner`, `lazys3`
- [ ] Find JS files and extract URLs: `gau`, `waybackurls`, `katana`
- [ ] Crawl the application with `gospider` or `hakrawler`

---

## Phase 3: Technology Fingerprinting

- [ ] Identify tech stack (Wappalyzer, HTTP headers, HTML source)
- [ ] Note CMS, frameworks, JavaScript libraries + versions
- [ ] Check for default files (readme.html, changelog.txt)
- [ ] Identify API gateway / WAF

---

## Phase 4: Vulnerability Testing

### Authentication & Session
- [ ] Test for username enumeration (different error messages)
- [ ] Test for brute-force with no rate limiting
- [ ] Test "Forgot Password" for account takeover
- [ ] Check JWT tokens (alg:none, weak secret, HS256/RS256 confusion)
- [ ] Test OAuth flows for open redirect, state bypass
- [ ] Check "Remember me" token entropy
- [ ] Test multi-factor authentication bypass
- [ ] Check session fixation

### Authorization
- [ ] Test IDOR on all object references
- [ ] Test horizontal privilege escalation (user A → user B data)
- [ ] Test vertical privilege escalation (user → admin)
- [ ] Test function-level access control (admin API calls as regular user)

### Input Validation
- [ ] Test all input fields for XSS (reflected, stored, DOM)
- [ ] Test all parameters for SQL injection
- [ ] Test file upload functionality
- [ ] Test for SSTI in template parameters
- [ ] Test for SSRF in URL parameters
- [ ] Test for XXE in XML-accepting endpoints
- [ ] Test for command injection in OS operations
- [ ] Test for path/directory traversal
- [ ] Test for open redirect in redirect/return URLs

### Business Logic
- [ ] Test for negative values in quantity/price fields
- [ ] Test for order of operations (skip payment steps, etc.)
- [ ] Test for race conditions in purchases, balance transfers
- [ ] Test coupon/promo code abuse (reuse, stacking, negative discount)
- [ ] Test for mass assignment vulnerabilities

### Other
- [ ] Check CORS policy and test for misconfiguration
- [ ] Check CSP headers for bypass potential
- [ ] Look for sensitive data in HTTP responses (API keys, PII)
- [ ] Test for subdomain takeover on all found subdomains
- [ ] Check GraphQL endpoints (introspection, batching)
- [ ] Test HTTP request smuggling (CL.TE / TE.CL)

---

## Phase 5: Reporting

- [ ] Document each finding with CVSS score
- [ ] Write clear reproduction steps (numbered)
- [ ] Capture Burp request/response screenshots
- [ ] Prepare a clean PoC without damaging real data
- [ ] Verify the vulnerability is actually in scope
- [ ] Submit report to the bug bounty platform

---

## Severity Quick Reference

| CVSS | Severity | Example |
|---|---|---|
| 9.0–10.0 | Critical | Unauthenticated RCE, Authentication bypass |
| 7.0–8.9 | High | SQLi with data leak, Stored XSS in admin |
| 4.0–6.9 | Medium | CSRF on sensitive action, Reflected XSS |
| 0.1–3.9 | Low | Info disclosure, Rate limit bypass on non-sensitive endpoint |
| 0.0 | Info | SSL misconfiguration, Missing headers |
