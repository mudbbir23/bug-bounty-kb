# 🔑 Insecure Direct Object Reference (IDOR)

## Overview

IDOR occurs when an application uses user-controllable input to access objects directly without proper authorization checks. Changing an ID in a request can expose another user's data.

---

## Finding IDOR

### Where to Look

- User IDs in URLs: `/api/users/1234`
- Order/invoice IDs: `/orders/5678`
- File names: `/files/report_2024.pdf`
- Account numbers, transaction IDs
- UUIDs (less obvious but still possible)
- Request body parameter: `{"userId": 123}`
- Hidden form fields
- Encoded values (base64, hashed IDs)

### Testing Approach

1. Create **two accounts** (victim + attacker)
2. Perform an action with account A → note the object IDs used
3. Switch to account B → replay request with account A's object IDs
4. Check if account B can access/modify account A's data

---

## Common Endpoints to Fuzz

```
GET  /api/users/{id}
GET  /api/orders/{id}
GET  /api/invoices/{id}
GET  /api/messages/{id}
POST /api/resetPassword?userId={id}
GET  /api/download?file=doc_{id}.pdf
DELETE /api/comments/{id}
PUT  /api/profile?user_id={id}
```

---

## IDOR in Hidden Parameters

Some apps don't show the ID in the URL but pass it in a header or hidden field:

```http
POST /api/updateEmail HTTP/1.1
Content-Type: application/json

{"email": "new@email.com", "uid": 1234}
```

Try changing `uid` to another user's ID.

---

## Parameter Pollution for IDOR

```
GET /api/user?id=victim_id&id=attacker_id
POST body: id=victim_id&id=attacker_id
```

---

## Encoded / Obfuscated IDs

```bash
# Base64 decode to find numeric ID
echo "MTIzNA==" | base64 -d   → 1234

# Try incrementing or using another user's ID, then re-encode
echo "1235" | base64           → MTIzNQ==
```

### GUID / UUID Analysis

Even UUIDs can be predictable. Check if:
- They are time-based UUIDs (v1) — extractable timestamp
- Sequential increments with random section
- Leaked via another endpoint

---

## Mass Assignment Leading to IDOR

If PUT/PATCH requests accept extra fields:

```json
{
  "name": "New Name",
  "role": "admin",     ← extra field
  "account_id": 5678   ← another user's ID
}
```

---

## IDOR via HTTP Method Switching

App checks authorization on `GET` but not on `POST` or `DELETE`.

```
GET /api/admin/user/1234 → 403 Forbidden
DELETE /api/admin/user/1234 → 200 OK  ← IDOR
```

---

## Impact Chain Examples

1. **Low severity IDOR** – Read victim's email address
2. **Medium severity** – Read private messages, access invoices
3. **High severity** – Change victim's password/email (account takeover)
4. **Critical** – Delete accounts, access financial data, admin actions

---

## Checklist

- [ ] Enumerate all object reference parameters in the application
- [ ] Test with two separate accounts on the same platform
- [ ] Test all HTTP methods (GET, POST, PUT, DELETE, PATCH)
- [ ] Test both URL parameters and request body parameters
- [ ] Check hidden form fields
- [ ] Decode base64/encoded IDs and manipulate them
- [ ] Test API endpoints separate from the web UI
- [ ] Check for reference in response that reveals another user's data

---

## Reporting Tips

- Clearly show the impact (data accessed or modified)
- Provide a step-by-step reproduction
- Show two Burp requests side by side (attacker vs victim)
- Highlight the exact parameter changed

---

## References

- [PortSwigger IDOR Labs](https://portswigger.net/web-security/access-control/idor)
- [PayloadsAllTheThings - IDOR](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/IDOR)
- [HackTricks - IDOR](https://book.hacktricks.xyz/pentesting-web/idor)
