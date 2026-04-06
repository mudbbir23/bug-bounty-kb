# 📊 GraphQL Security Testing (Tech Guide)

## Overview

See also: [GraphQL Vulnerabilities in web-vulnerabilities section](../../web-vulnerabilities/graphql/README.md). This page covers **technology-specific** testing — identifying GraphQL in an application, tooling, and common framework misconfigs.

---

## Identifying GraphQL

```bash
# Common GraphQL endpoint paths
/graphql
/api/graphql
/graphiql
/playground
/console

# Look for in JS source
grep -r "graphql\|gql\|ApolloClient\|GraphQLClient" js_files/

# Fingerprint via introspection
curl -X POST http://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{__typename}"}'
# If response: {"data":{"__typename":"Query"}} → GraphQL confirmed!
```

---

## Testing Process

```bash
# Step 1: Dump schema (if introspection enabled)
curl -X POST http://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ __schema { types { name fields { name } } } }"}'

# Step 2: Use InQL Burp extension to auto-generate all queries

# Step 3: Test each query/mutation for:
# - IDOR (change IDs)
# - Unauthorized access (try with different auth tokens)
# - Injection (SQLi, SSTI in string fields)
# - Sensitive data in response
```

---

## GraphQL-Specific Tools

```bash
# GraphQL Voyager – visualize schema
# Upload introspection result to: https://ivangoncharov.github.io/graphql-voyager/

# InQL – Burp Suite extension
# Install from BApp Store → automatically maps all endpoints

# graphql-cop – audit common GraphQL security issues
pip install graphql-cop
graphql-cop -t https://target.com/graphql

# clairvoyance – field enumeration without introspection
pip install clairvoyance
clairvoyance -u https://target.com/graphql -w wordlist.txt -o schema.json

# Altair GraphQL Client – full-featured testing client
# Download from: https://altairgraphql.dev/
```

---

## Common Misconfigurations by Framework

### Apollo Server (Node.js)

```javascript
// Insecure: introspection enabled in production
const server = new ApolloServer({
  introspection: true,   // Should be false in prod
  playground: true,      // Should be false in prod
});
```

### Graphene (Python/Django)

```python
# Check for exposed introspection
GRAPHQL_DEBUG = True  # Should be False in prod
```

### hasura

```bash
# Hasura admin secret sometimes exposed or default
X-Hasura-Admin-Secret: changeme

# Check for unauthenticated access to Hasura console
http://target.com/console/
```

---

## Depth & Complexity Attacks

If no query depth limit is set:

```graphql
# Deeply nested query to DoS server
{
  user {
    friends {
      friends {
        friends {
          friends {
            friends {
              name email
            }
          }
        }
      }
    }
  }
}
```

---

## Checklist

- [ ] Find the GraphQL endpoint
- [ ] Test if introspection is enabled
- [ ] Use InQL to generate all queries and mutations
- [ ] Run graphql-cop for automated checks
- [ ] Test each endpoint for IDOR by modifying IDs
- [ ] Test with different auth tokens (no auth, unprivileged, other user)
- [ ] Test batching for rate-limit bypass
- [ ] Test for deep query / complexity DoS
- [ ] Check for Hasura admin secret or console exposure

---

## References

- [InQL Burp Extension](https://github.com/doyensec/inql)
- [graphql-cop](https://github.com/nicholasaleks/graphql-cop)
- [HackTricks - GraphQL](https://book.hacktricks.xyz/network-services-pentesting/pentesting-web/graphql)
- [Apollo Server Security](https://www.apollographql.com/docs/apollo-server/security/authentication/)
