# ⚖️ Severity Ratings Guide

## Overview

Accurately rating the severity of your findings is critical. Too high = credibility loss. Too low = getting underpaid. Use CVSS as the baseline, then adjust based on platform context.

---

## CVSS v3.1 Base Score

### Scoring Vectors

| Metric | Options |
|---|---|
| **Attack Vector (AV)** | Network (N) / Adjacent (A) / Local (L) / Physical (P) |
| **Attack Complexity (AC)** | Low (L) / High (H) |
| **Privileges Required (PR)** | None (N) / Low (L) / High (H) |
| **User Interaction (UI)** | None (N) / Required (R) |
| **Scope (S)** | Unchanged (U) / Changed (C) |
| **Confidentiality (C)** | None (N) / Low (L) / High (H) |
| **Integrity (I)** | None (N) / Low (L) / High (H) |
| **Availability (A)** | None (N) / Low (L) / High (H) |

**Calculator:** https://www.first.org/cvss/calculator/3.1

### Score Ranges

| Score | Severity |
|---|---|
| 0.0 | None |
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

---

## Real-World Examples

### Critical (9.0–10.0)

```
CVSS: AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H

Examples:
- Unauthenticated Remote Code Execution (RCE)
- SQL Injection dumping full user database with plaintext passwords
- Authentication bypass → admin access without credentials
- Unauthenticated account takeover for all users
```

### High (7.0–8.9)

```
CVSS: AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N

Examples:
- SQLi with PII data exposure (no auth required)
- Stored XSS in admin panel → admin account takeover
- SSRF accessing AWS IAM credentials
- IDOR → read any user's messages / private data
- JWT secret brute-forced → full account access
```

### Medium (4.0–6.9)

```
CVSS: AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N

Examples:
- Reflected XSS (user interaction required)
- CSRF on sensitive action (change email, delete account)
- Open redirect (no credential theft demo'd)
- IDOR → read own data of another user (low sensitivity)
- Insecure direct object reference on non-sensitive object
- Rate limit bypass on OTP (requires attacker knows target username)
```

### Low (0.1–3.9)

```
CVSS: AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N

Examples:
- User enumeration via error messages
- Missing Secure/HttpOnly cookie flags on non-session cookies
- Information disclosure (stack traces, version numbers)
- Self-XSS (only affects own account)
- Clickjacking with no sensitive action
- Low-impact CSRF (e.g., change profile picture)
```

### Informative / N/A

```
Examples:
- Missing headers (CSP, HSTS, X-Frame-Options) with no weaponizable impact
- SSL/TLS issues on non-production endpoints
- Best practice violations
- Theoretical vulnerabilities with no reproducible PoC
- Out-of-scope targets
```

---

## Platform-Specific Severity

### HackerOne

HackerOne uses `none / low / medium / high / critical` aligned with CVSS.

### Bugcrowd VRT (Vulnerability Rating Taxonomy)

Bugcrowd has its own detailed taxonomy:

```
P1 = Critical: ATO, RCE, SQLi with significant data access
P2 = High: Significant auth bypass, high-impact injection
P3 = Medium: CSRF on sensitive action, reflected XSS
P4 = Low: Info disclosure, missing security headers
P5 = Informative
```

Reference: https://bugcrowd.com/vulnerability-rating-taxonomy

---

## Downgrade Reasons (When to Rate Lower)

- Requires admin privileges already
- Requires physical access to device
- Already documented / known issue
- Requires complex social engineering
- Affects only the attacker's own account
- Data already publicly available
- No sensitive data in scope of impact

---

## Upgrade Reasons (When to Rate Higher)

- Large number of affected users
- Sensitive financial or health data
- Chain of vulnerabilities = greater combined impact
- No authentication required
- Cross-account / cross-organization impact
- Persistence after user logout

---

## References

- [FIRST CVSS v3.1 Calculator](https://www.first.org/cvss/calculator/3.1)
- [Bugcrowd VRT](https://bugcrowd.com/vulnerability-rating-taxonomy)
- [HackerOne Severity Guidance](https://docs.hackerone.com/en/articles/8475488-severity)
- [OWASP Risk Rating Methodology](https://owasp.org/www-community/OWASP_Risk_Rating_Methodology)
