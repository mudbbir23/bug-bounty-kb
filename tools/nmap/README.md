# 🗺️ Nmap Cheatsheet

## Overview

Nmap is the industry-standard network mapper. It discovers hosts, open ports, running services, OS fingerprints, and can run scripts for vulnerability detection.

---

## Basic Scans

```bash
# Ping scan (host discovery, no port scan)
nmap -sn 192.168.1.0/24

# Quick port scan (top 1000 ports)
nmap target.com

# All ports
nmap -p- target.com

# Specific ports
nmap -p 80,443,8080,8443 target.com

# Port range
nmap -p 1-65535 target.com
```

---

## Scan Types

```bash
# SYN scan (stealth, default for root) – fastest
nmap -sS target.com

# TCP Connect scan (no root required)
nmap -sT target.com

# UDP scan (slower)
nmap -sU target.com

# Combined TCP+UDP
nmap -sS -sU target.com

# NULL scan (stealth)
nmap -sN target.com

# FIN scan (stealth)
nmap -sF target.com

# Xmas scan (stealth)
nmap -sX target.com
```

---

## Service & Version Detection

```bash
# Service version detection
nmap -sV target.com

# Aggressive version detection (slower)
nmap -sV --version-intensity 9 target.com

# OS detection
nmap -O target.com

# Full fingerprint (OS + service + script)
nmap -A target.com
```

---

## Speed / Timing Templates

```bash
# Timing: T0 (paranoid) to T5 (insane)
nmap -T4 target.com    # Aggressive (fast, good for reliable networks)
nmap -T3 target.com    # Normal (default)
nmap -T2 target.com    # Polite (slower, less bandwidth)
nmap -T1 target.com    # Sneaky (IDS evasion)
nmap -T0 target.com    # Paranoid (very slow, IDS evasion)
```

---

## NSE Scripts (Nmap Scripting Engine)

```bash
# Default scripts
nmap -sC target.com

# Specific script
nmap --script=http-title target.com
nmap --script=banner target.com
nmap --script=ssl-cert target.com

# Script category
nmap --script=safe target.com
nmap --script=vuln target.com       # Run all vuln scripts
nmap --script=exploit target.com    # Run all exploit scripts (careful!)
nmap --script=discovery target.com

# Multiple scripts
nmap --script=http-title,http-headers,ssl-cert target.com

# HTTP scripts
nmap --script=http-enum -p 80 target.com          # Enumerate web paths
nmap --script=http-wordpress-brute -p 80 target.com
nmap --script=http-sql-injection -p 80 target.com

# SMB scripts
nmap --script=smb-vuln* -p 445 target.com
nmap --script=smb-enum-shares -p 445 target.com
nmap --script=smb-os-discovery -p 445 target.com

# SSH
nmap --script=ssh-auth-methods target.com
nmap --script=ssh-brute -p 22 target.com

# FTP
nmap --script=ftp-anon -p 21 target.com
nmap --script=ftp-brute -p 21 target.com
```

---

## Output Formats

```bash
# Normal text output file
nmap -oN scan.txt target.com

# XML output (import to Metasploit, etc.)
nmap -oX scan.xml target.com

# Grepable output
nmap -oG scan.gnmap target.com

# All formats
nmap -oA scan target.com     # creates scan.nmap, scan.xml, scan.gnmap
```

---

## Firewall / IDS Evasion

```bash
# Fragment packets
nmap -f target.com

# Decoys (spoof source IPs)
nmap -D RND:10 target.com
nmap -D 1.2.3.4,5.6.7.8,ME target.com

# Spoof source IP (requires raw socket)
nmap -S 192.168.1.1 target.com

# Random data in packets
nmap --data-length 25 target.com

# Slow scan to evade IDS
nmap -T1 -sS target.com
```

---

## Common Bug Bounty Workflows

```bash
# Phase 1: Quick host discovery across /24
nmap -sn 192.168.1.0/24 -oG hosts.gnmap
grep Up hosts.gnmap | awk '{print $2}' > live_hosts.txt

# Phase 2: Top ports on live hosts
nmap -iL live_hosts.txt --top-ports 1000 -sV -oN nmap_service_scan.txt

# Phase 3: Full port scan on interesting hosts
nmap -p- -sV -iL interesting_hosts.txt -T4 -oN nmap_full.txt

# Phase 4: Run vuln scripts on found services
nmap -iL live_hosts.txt -sV --script=vuln -oN nmap_vuln.txt

# Parse nmap XML for open ports
python3 -c "
import xml.etree.ElementTree as ET
tree = ET.parse('scan.xml')
for host in tree.findall('.//host'):
    ip = host.find('address').get('addr')
    for port in host.findall('.//port'):
        if port.find('state').get('state') == 'open':
            print(f'{ip}:{port.get(\"portid\")}')
"
```

---

## References

- [Nmap Official Docs](https://nmap.org/book/man.html)
- [NSE Script Reference](https://nmap.org/nsedoc/)
- [HackTricks - Nmap](https://book.hacktricks.xyz/generic-methodologies-and-resources/pentesting-network/nmap-summary-esp)
