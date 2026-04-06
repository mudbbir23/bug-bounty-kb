# 🔍 ffuf Cheatsheet

## Overview

ffuf (Fuzz Faster U Fool) is a fast web fuzzer for directory discovery, parameter fuzzing, virtual host discovery, and more.

---

## Installation

```bash
go install github.com/ffuf/ffuf/v2@latest
# or
apt install ffuf
```

---

## Basic Directory Fuzzing

```bash
# Basic
ffuf -u https://target.com/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt

# With extensions
ffuf -u https://target.com/FUZZ -w wordlist.txt -e .php,.html,.txt,.bak,.old,.zip

# Recursive
ffuf -u https://target.com/FUZZ -w wordlist.txt -recursion -recursion-depth 3

# Follow redirects
ffuf -u https://target.com/FUZZ -w wordlist.txt -L

# With cookies (authenticated scan)
ffuf -u https://target.com/FUZZ -w wordlist.txt -b "session=TOKEN"

# With custom header
ffuf -u https://target.com/FUZZ -w wordlist.txt -H "Authorization: Bearer TOKEN"
```

---

## Filter & Match Options

```bash
# Match by status code
-mc 200,204,301,302,307,401,403

# Filter out status code
-fc 404

# Match by response size
-ms 1234

# Filter by response size
-fs 0,1234

# Filter by word count
-fw 10

# Filter by line count
-fl 5

# Match by regex in response
-mr "admin"

# Filter by regex
-fr "Not Found"
```

---

## Parameter Fuzzing

```bash
# GET parameter discovery
ffuf -u "https://target.com/page?FUZZ=value" \
  -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
  -fs 0 -mc all

# POST parameter discovery
ffuf -u "https://target.com/page" -X POST \
  -d "FUZZ=value" \
  -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -fs 1234

# Fuzz parameter VALUES
ffuf -u "https://target.com/page?id=FUZZ" \
  -w /usr/share/seclists/Fuzzing/LFI/LFI-Jhaddix.txt \
  -mc 200
```

---

## ID / IDOR Fuzzing

```bash
# Number range
ffuf -u "https://target.com/api/user/FUZZ" \
  -w <(seq 1 10000) \
  -mc 200 -t 50

# UUID list
ffuf -u "https://target.com/api/order/FUZZ" \
  -w uuids.txt \
  -mc 200
```

---

## Virtual Host Discovery

```bash
# Find subdomains / vhosts
ffuf -u http://target.com/ \
  -H "Host: FUZZ.target.com" \
  -w /usr/share/seclists/Discovery/DNS/namelist.txt \
  -fs 4242   # filter by default page size
```

---

## JSON Body Fuzzing

```bash
ffuf -u "https://target.com/api/login" \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"FUZZ","password":"password"}' \
  -w usernames.txt \
  -mc 200
```

---

## Multiple Positions (Pitchfork / Cluster Bomb)

```bash
# Pitchfork (W1+W2 in parallel, one pair per request)
ffuf -u "https://target.com/api?user=W1&pass=W2" \
  -w users.txt:W1 \
  -w passwords.txt:W2 \
  -mode pitchfork

# Clusterbomb (all combinations)
ffuf -u "https://target.com/api?user=W1&pass=W2" \
  -w users.txt:W1 \
  -w passwords.txt:W2 \
  -mode clusterbomb
```

---

## Output Options

```bash
# Save output as JSON
ffuf -u https://target.com/FUZZ -w wordlist.txt -o results.json -of json

# Save as CSV
ffuf -u https://target.com/FUZZ -w wordlist.txt -o results.csv -of csv

# Colorized output (default)
# -c flag for color
ffuf -u https://target.com/FUZZ -w wordlist.txt -c
```

---

## Performance Tuning

```bash
# Threads (default 40)
-t 100

# Rate limit (requests per second)
-rate 100

# Timeout per request (seconds)
-timeout 5

# Delay between requests (ms range)
-p 0.1   # 100ms between requests (be nice to target)
```

---

## Recommended Wordlists

```
/usr/share/seclists/Discovery/Web-Content/common.txt
/usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt
/usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt
/usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt
/usr/share/seclists/Discovery/DNS/namelist.txt
/usr/share/seclists/Fuzzing/LFI/LFI-Jhaddix.txt
```

---

## References

- [ffuf GitHub](https://github.com/ffuf/ffuf)
- [SecLists](https://github.com/danielmiessler/SecLists)
- [ffuf Wiki](https://github.com/ffuf/ffuf/wiki)
