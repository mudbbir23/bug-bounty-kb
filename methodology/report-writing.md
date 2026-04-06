# ✍️ Writing High-Quality Vulnerability Reports

## Overview

A great report is as important as finding the vulnerability. Poorly written reports get triaged as "informative" or low severity. Clear, concise, impactful reports get paid faster and rated higher.

---

## Report Structure Template

```
Title: [VULN TYPE] in [FEATURE/ENDPOINT] leading to [IMPACT]

Examples:
✅ "Stored XSS in Profile Bio leads to Account Takeover via Admin Panel"
✅ "IDOR in /api/orders/{id} exposes other users' purchase history"
❌ "XSS found"
❌ "Security issue"
```

---

## Full Report Template

```markdown
## Summary

A brief, 2-3 sentence description of the vulnerability, where it is, and what the impact is.

Example:
> The endpoint `/api/v1/user/profile` does not validate that the authenticated user 
> owns the `user_id` parameter, allowing any authenticated attacker to read or modify 
> any other user's profile data. This could lead to full account takeover for all users.

---

## Vulnerability Details

**Type:** Insecure Direct Object Reference (IDOR)  
**Endpoint:** `PUT /api/v1/user/profile`  
**Parameter:** `user_id` (request body)  
**Authentication Required:** Yes (any registered user)  
**CVSS Score:** 8.1 (High)

---

## Steps to Reproduce

1. Register two accounts: Account A (attacker) and Account B (victim)
2. Log in to Account A and navigate to the profile settings page
3. Use Burp Suite to intercept the profile update request
4. Observe the `user_id` field in the JSON body set to your own ID
5. Change `user_id` to Account B's user ID
6. Forward the request — note that Account B's profile is now modified

---

## Proof of Concept

**Request (Attacker modifying victim's profile):**
POST /api/v1/user/profile HTTP/1.1
Host: target.com
Authorization: Bearer <ATTACKER_TOKEN>
Content-Type: application/json

{"user_id": "VICTIM_ID", "email": "hacked@attacker.com"}

**Response:**
HTTP/1.1 200 OK
{"success": true, "message": "Profile updated"}

---

## Impact

An attacker can:
- Read private profile information of any user
- Modify any user's email, password reset email, or phone number
- Take over any account by changing their email and initiating a password reset

This affects all X,XXX,XXX registered users on the platform.

---

## Remediation

Server-side validation must ensure the authenticated user's ID (derived from the JWT/session token) matches the `user_id` parameter before processing the request. Never trust client-supplied user identifiers.
```

---

## Severity Ratings

### CVSS v3.1 Quick Scoring

| Factor | Options |
|---|---|
| Attack Vector | Network / Adjacent / Local / Physical |
| Attack Complexity | Low / High |
| Privileges Required | None / Low / High |
| User Interaction | None / Required |
| Confidentiality Impact | None / Low / High |
| Integrity Impact | None / Low / High |
| Availability Impact | None / Low / High |

**Calculator:** https://www.first.org/cvss/calculator/3.1

### Platform Severity (HackerOne)

| Severity | Examples |
|---|---|
| Critical | RCE, XXE with file read, SQLi with PII dump, ATO without interaction |
| High | SQLi, Stored XSS on admin, OAuth account takeover, IDOR exposing PII |
| Medium | CSRF on sensitive action, Reflected XSS, Unvalidated redirect |
| Low | Info disclosure, rate limiting missing on non-sensitive endpoints |
| Informative | Best practice issues, already known issues |

---

## Tips for Faster Triage

1. **Be concise** – Triagers read dozens of reports. Front-load the impact.
2. **Clear PoC** – Numbered steps that anyone can reproduce
3. **Attach screenshots/videos** – Show the vulnerability in action
4. **Show impact** – Don't just say "XSS exists," show what data is extractable
5. **Don't modify real user data** – Use your own test accounts throughout
6. **Be honest about severity** – Inflating severity damages your reputation
7. **Redact sensitive data** – If you accidentally captured real PII, redact before submitting

---

## Common Mistakes

| Mistake | Fix |
|---|---|
| Vague title | Be specific: type + location + impact |
| Missing PoC | Always include working reproduction steps |
| Overstated severity | Self-assess honestly using CVSS |
| Testing out of scope | Read the policy first |
| Submitting duplicates | Check if already reported |
| Sharing before disclosure | Follow coordinated disclosure |

---

## References

- [HackerOne Disclosure Guidelines](https://www.hackerone.com/disclosure-guidelines)
- [Bugcrowd Vulnerability Rating Taxonomy](https://bugcrowd.com/vulnerability-rating-taxonomy)
- [FIRST CVSS v3.1 Spec](https://www.first.org/cvss/specification-document)
