# 📋 Useful Wordlists

## Overview

The right wordlist is as important as the right tool. This page tracks the best wordlists for every use case in bug bounty hunting.

---

## SecLists (The Essential Collection)

```bash
# Install
git clone https://github.com/danielmiessler/SecLists.git ~/wordlists/seclists
# Or: apt install seclists  (installs to /usr/share/seclists)

# Structure:
/usr/share/seclists/
├── Discovery/
│   ├── Web-Content/           # Directory & file fuzzing
│   ├── DNS/                   # Subdomain brute-force
│   └── Infrastructure/       # Network scanning
├── Fuzzing/
│   ├── LFI/                   # LFI payloads
│   ├── SQLi/                  # SQL injection payloads
│   ├── XSS/                   # XSS payloads
│   └── SSRF/                  # SSRF payloads
├── Passwords/
│   ├── Common-Credentials/   # Common username:password combos
│   └── Leaked-Databases/     # RockYou, etc.
└── Usernames/                 # Username lists
```

---

## Best Lists by Use Case

### Directory / File Fuzzing

```
/usr/share/seclists/Discovery/Web-Content/common.txt                     (4713 entries, fast)
/usr/share/seclists/Discovery/Web-Content/directory-list-2.3-small.txt   (87650, medium)
/usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt  (220560, thorough)
/usr/share/seclists/Discovery/Web-Content/big.txt                        (large, slow)
```

### API Endpoint Fuzzing

```
/usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt
/usr/share/seclists/Discovery/Web-Content/api/api-endpoints-res.txt
/usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt   # parameter names
```

### Subdomain Brute-Force

```
/usr/share/seclists/Discovery/DNS/namelist.txt                 (fast, common names)
/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt     (top 5k)
/usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt    (top 20k)
/usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt   (top 110k)
/usr/share/seclists/Discovery/DNS/dns-Jhaddix.txt              (curated for BB)
```

### Password Lists

```
/usr/share/wordlists/rockyou.txt                           (14M entries)
/usr/share/seclists/Passwords/Common-Credentials/10-million-password-list-top-1000.txt
/usr/share/seclists/Passwords/Common-Credentials/10k-most-common.txt
/usr/share/seclists/Passwords/xato-net-10-million-passwords.txt
```

### Username Lists

```
/usr/share/seclists/Usernames/top-usernames-shortlist.txt
/usr/share/seclists/Usernames/Names/names.txt
/usr/share/seclists/Usernames/cirt-default-usernames.txt   # default usernames
```

### Payload Lists

```
# LFI
/usr/share/seclists/Fuzzing/LFI/LFI-Jhaddix.txt
/usr/share/seclists/Fuzzing/LFI/LFI-gracefulsecurity-linux.txt
/usr/share/seclists/Fuzzing/LFI/LFI-gracefulsecurity-windows.txt

# SQLi
/usr/share/seclists/Fuzzing/SQLi/Generic-SQLi.txt
/usr/share/seclists/Fuzzing/SQLi/quick-SQLi.txt

# XSS
/usr/share/seclists/Fuzzing/XSS/XSS-Jhaddix.txt
/usr/share/seclists/Fuzzing/XSS/XSS-BruteLogic.txt

# SSRF
/usr/share/seclists/Fuzzing/SSRF/SSRF-Testing.txt
```

---

## Assetnote Wordlists (Large / Curated)

```bash
# Download from: https://wordlists.assetnote.io/

# Best for bug bounty:
best-dns-wordlist.txt          # 9.5M subdomain entries (curated)
httparchive_directories_1m_2023_04_28.txt  # 1M web directories

# Download example:
curl -O https://wordlists.assetnote.io/data/manual/best-dns-wordlist.txt
```

---

## Custom Wordlist Generation

```bash
# CeWL – generate wordlist from website content
cewl https://target.com -d 3 -m 5 -w custom_wordlist.txt

# Hashcat mangling rules (password mutations)
hashcat --stdout -a 0 wordlist.txt -r /usr/share/hashcat/rules/best64.rule > mangled.txt

# Mentalist (GUI-based custom wordlist)
# https://github.com/sc0tfree/mentalist
```

---

## GitHub Wordlists Repository

```bash
# FuzzDB
git clone https://github.com/fuzzdb-project/fuzzdb.git

# PayloadsAllTheThings (payloads per vuln type)
git clone https://github.com/swisskyrepo/PayloadsAllTheThings.git

# jhaddix's all.txt (massive DNS wordlist, 2M entries)
curl -O https://gist.githubusercontent.com/jhaddix/86a06c5dc309d08580a018c66354a056/raw/f58e82c9abfa46a932eb92edbe6b18214141439b/all.txt
```

---

## Wordlist Management Tips

```bash
# Deduplicate and sort
sort -u biglist.txt -o biglist.txt

# Count lines
wc -l wordlist.txt

# Combine lists
cat list1.txt list2.txt | sort -u > combined.txt

# Filter by length
awk 'length($0) >= 5 && length($0) <= 15' wordlist.txt

# Convert to lowercase
tr '[:upper:]' '[:lower:]' < wordlist.txt > lower.txt
```

---

## References

- [SecLists GitHub](https://github.com/danielmiessler/SecLists)
- [Assetnote Wordlists](https://wordlists.assetnote.io/)
- [FuzzDB](https://github.com/fuzzdb-project/fuzzdb)
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)
