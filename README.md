# 🐛 Bug Bounty Knowledge Base

A comprehensive, community-friendly knowledge base for web application security research, penetration testing, and bug bounty hunting. Organized for quick reference during engagements.

> **Disclaimer:** All techniques documented here are for **authorized security testing only**. Always obtain written permission before testing any system you don't own.

---

## 📚 Table of Contents

### 🔴 Web Vulnerabilities

| Category | Description |
|---|---|
| [SQL Injection](./web-vulnerabilities/sql-injection/README.md) | Classic & blind SQLi, error-based, time-based, OOB |
| [Cross-Site Scripting (XSS)](./web-vulnerabilities/xss/README.md) | Reflected, Stored, DOM-based XSS |
| [Cross-Site Request Forgery (CSRF)](./web-vulnerabilities/csrf/README.md) | Token bypass, SameSite cookie abuse |
| [Server-Side Request Forgery (SSRF)](./web-vulnerabilities/ssrf/README.md) | Internal service access, cloud metadata |
| [XXE Injection](./web-vulnerabilities/xxe/README.md) | XML External Entity attacks |
| [Insecure Deserialization](./web-vulnerabilities/insecure-deserialization/README.md) | Java, PHP, Python object injection |
| [File Upload Vulnerabilities](./web-vulnerabilities/file-upload/README.md) | Extension bypass, magic bytes, RCE via upload |
| [Open Redirect](./web-vulnerabilities/open-redirect/README.md) | URL parameter manipulation |
| [IDOR](./web-vulnerabilities/idor/README.md) | Insecure Direct Object Reference |
| [Business Logic Flaws](./web-vulnerabilities/business-logic/README.md) | Rate limiting, price manipulation, workflow bypass |
| [Authentication & Session](./web-vulnerabilities/auth-session/README.md) | Broken auth, JWT attacks, session fixation |
| [Command Injection](./web-vulnerabilities/command-injection/README.md) | OS command injection patterns |
| [Template Injection (SSTI)](./web-vulnerabilities/ssti/README.md) | Server-Side Template Injection |
| [Host Header Injection](./web-vulnerabilities/host-header/README.md) | Password reset poisoning, cache poisoning |
| [HTTP Request Smuggling](./web-vulnerabilities/http-smuggling/README.md) | CL.TE and TE.CL desync attacks |
| [Subdomain Takeover](./web-vulnerabilities/subdomain-takeover/README.md) | Dangling DNS, stale cloud resources |
| [CORS Misconfiguration](./web-vulnerabilities/cors/README.md) | Wildcard origins, null origin bypass |
| [Path Traversal](./web-vulnerabilities/path-traversal/README.md) | Directory traversal, LFI/RFI |
| [GraphQL Vulnerabilities](./web-vulnerabilities/graphql/README.md) | Introspection, batching attacks, injection |

---

### 🛡️ Bypass Techniques

| Category | Description |
|---|---|
| [403 Forbidden Bypass](./bypass-techniques/403-bypass/README.md) | Header tricks, path normalization, verb tampering |
| [WAF Bypass](./bypass-techniques/waf-bypass/README.md) | Encoding, obfuscation, chunked encoding |
| [Rate Limit Bypass](./bypass-techniques/rate-limit-bypass/README.md) | IP rotation, header spoofing |
| [Authentication Bypass](./bypass-techniques/auth-bypass/README.md) | Default creds, logic flaws, token forgery |
| [Filter Bypass (XSS)](./bypass-techniques/xss-filter-bypass/README.md) | Encoding chains, event handlers, CSP bypass |
| [Captcha Bypass](./bypass-techniques/captcha-bypass/README.md) | Parameter removal, replay, OCR techniques |

---

### 🔍 Reconnaissance

| Category | Description |
|---|---|
| [Google Dorks](./recon/google-dorks/README.md) | Targeted Google search operators |
| [Shodan Dorks](./recon/shodan-dorks/README.md) | Internet-facing service discovery |
| [GitHub Dorks](./recon/github-dorks/README.md) | Source code & secret leaks |
| [Subdomain Enumeration](./recon/subdomain-enum/README.md) | Tools, techniques, passive & active recon |
| [OSINT Techniques](./recon/osint/README.md) | Social engineering, footprinting |
| [API Discovery](./recon/api-discovery/README.md) | Finding undocumented endpoints |
| [Cloud Asset Discovery](./recon/cloud-recon/README.md) | AWS, GCP, Azure bucket enumeration |

---

### 🏗️ Technology-Specific Guides

| Technology | Notes |
|---|---|
| [WordPress](./tech-specific/wordpress/README.md) | Plugin vulns, xmlrpc, user enum |
| [Jenkins](./tech-specific/jenkins/README.md) | Groovy script console, unauthenticated RCE |
| [Apache / Nginx](./tech-specific/web-servers/README.md) | Misconfigurations, alias traversal |
| [Spring Boot](./tech-specific/spring-boot/README.md) | Actuator exposure, Spring4Shell |
| [Jira & Confluence](./tech-specific/atlassian/README.md) | CVEs, SSRF, user enumeration |
| [phpMyAdmin](./tech-specific/phpmyadmin/README.md) | Auth bypass, SQL execution, file read |
| [Docker & Kubernetes](./tech-specific/containers/README.md) | Exposed APIs, privilege escalation |
| [AWS Misconfigurations](./tech-specific/aws/README.md) | S3, IAM, lambda, metadata service |
| [GraphQL Endpoints](./tech-specific/graphql/README.md) | Introspection, batching, injection |

---

### 🧰 Tools & Cheatsheets

| Tool | Notes |
|---|---|
| [Burp Suite Tips](./tools/burp-suite/README.md) | Extensions, match-replace, tips |
| [ffuf Cheatsheet](./tools/ffuf/README.md) | Fuzzing web directories and parameters |
| [Nuclei Templates](./tools/nuclei/README.md) | Custom template writing, useful templates |
| [SQLMap Usage](./tools/sqlmap/README.md) | Advanced SQLMap flags and techniques |
| [Amass & Subfinder](./tools/subdomain-tools/README.md) | Subdomain enumeration tools |
| [Nmap Cheatsheet](./tools/nmap/README.md) | Service discovery and NSE scripts |

---

### 📖 Methodology

| Section | Description |
|---|---|
| [Recon Methodology](./methodology/recon.md) | Full recon workflow from scope to subdomains |
| [Testing Checklist](./methodology/checklist.md) | Bug bounty engagement checklist |
| [Report Writing](./methodology/report-writing.md) | Writing high-quality vulnerability reports |
| [Severity Ratings](./methodology/severity.md) | CVSS, OWASP, and platform-specific ratings |

---

### 🏆 Resources & References

| Resource | Description |
|---|---|
| [Bug Bounty Platforms](./resources/platforms.md) | HackerOne, Bugcrowd, Intigriti, Synack |
| [Learning Resources](./resources/learning.md) | Books, courses, CTFs, write-ups |
| [Useful Wordlists](./resources/wordlists.md) | SecLists, Assetnote, custom lists |
| [Browser Extensions](./resources/extensions.md) | Wappalyzer, HackBar, FoxyProxy |

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/bug-bounty-kb.git
cd bug-bounty-kb

# Browse notes locally using any markdown viewer
# Recommended: VS Code with the "Markdown All in One" extension
```

## 🤝 Contributing

Pull requests welcome! Follow the existing folder structure and use the note template in each folder's README.

---

*Last updated: 2026 | Built for the bug bounty community*
