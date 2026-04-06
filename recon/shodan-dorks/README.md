# 📡 Shodan Dorks

## Overview

Shodan is a search engine for internet-connected devices. It indexes banners, services, certificates, and metadata — making it invaluable for discovering exposed infrastructure.

---

## Basic Search Syntax

| Filter | Description | Example |
|---|---|---|
| `hostname:` | Filter by hostname | `hostname:target.com` |
| `org:` | Filter by organization | `org:"Target Corp"` |
| `net:` | Filter by IP/CIDR | `net:192.168.1.0/24` |
| `ip:` | Specific IP | `ip:1.2.3.4` |
| `port:` | Filter by port | `port:8080` |
| `os:` | Operating system | `os:"Windows Server 2019"` |
| `country:` | Country code | `country:US` |
| `city:` | City name | `city:London` |
| `product:` | Software name | `product:nginx` |
| `version:` | Software version | `version:2.4.49` |
| `ssl.cert.subject.cn:` | SSL cert CN | `ssl.cert.subject.cn:target.com` |
| `http.title:` | Page title | `http.title:"admin"` |
| `http.html:` | HTML content | `http.html:"password"` |
| `before:` | Date filter | `before:2024-01-01` |

---

## Exposed Services by Port

```
port:22 hostname:target.com           → SSH
port:23 hostname:target.com           → Telnet (insecure!)
port:25 hostname:target.com           → SMTP
port:3389 hostname:target.com         → RDP
port:5900 hostname:target.com         → VNC
port:27017 hostname:target.com        → MongoDB
port:9200 hostname:target.com         → Elasticsearch
port:6379 hostname:target.com         → Redis
port:5432 hostname:target.com         → PostgreSQL
port:3306 hostname:target.com         → MySQL
port:8080 hostname:target.com         → HTTP alternate
port:8443 hostname:target.com         → HTTPS alternate
port:4848 hostname:target.com         → GlassFish admin
port:2375 hostname:target.com         → Docker daemon (unauthenticated)
port:2376 hostname:target.com         → Docker TLS
```

---

## Admin Panels & Management Interfaces

```
http.title:"Dashboard" org:"Target Corp"
http.title:"phpMyAdmin" hostname:target.com
http.title:"Kibana" hostname:target.com
http.title:"Grafana" hostname:target.com
http.title:"Jenkins" hostname:target.com
http.title:"Webmin" hostname:target.com
http.title:"cPanel" hostname:target.com
http.title:"WHM" hostname:target.com
http.title:"pfSense" hostname:target.com
http.title:"Jupyter Notebook" org:"Target Corp"
```

---

## Default Credentials Targets

```
# Printers
http.title:"HP" port:9100
http.title:"Xerox" port:80

# Network devices
http.title:"Login" product:"Cisco"
http.title:"RouterOS" 

# IoT / Cameras
http.title:"IP Camera" country:US
product:"Hikvision" port:8080

# Industrial Control Systems
product:"Siemens" port:102
http.title:"SCADA"
```

---

## Cloud & Infrastructure

```
# AWS EC2 instances leaking metadata endpoint
http.html:"169.254.169.254" hostname:target.com

# Kubernetes dashboards
http.title:"Kubernetes Dashboard" org:"Target Corp"
port:6443 org:"Target Corp"   → Kubernetes API

# Docker API exposed
port:2375 org:"Target Corp"

# Consul
port:8500 http.title:"Consul"

# Prometheus
port:9090 http.title:"Prometheus"
```

---

## Database Exposure (Unauthenticated)

```
# Elasticsearch with no auth
port:9200 product:"Elasticsearch" country:US

# MongoDB
port:27017 product:"MongoDB" -authentication

# Redis no auth
port:6379 "redis_version"

# CouchDB
port:5984 http.title:"CouchDB"
```

---

## Vulnerable Versions

```
# Apache Log4Shell affected
product:"Apache" version:"2.14"

# ProxyLogon (Exchange)
product:"Microsoft Exchange" port:443

# Spring4Shell
product:"Spring" port:8080

# Citrix Bleed
product:"Citrix NetScaler"

# Old Apache
product:"Apache httpd" version:"2.4.49"
product:"Apache httpd" version:"2.4.50"
```

---

## Certificate-Based Recon

```
# Find all subdomains via SSL cert
ssl.cert.subject.cn:*.target.com
ssl:target.com
ssl.cert.subject.cn:"target.com"

# Self-signed certs (possible dev/internal)
ssl.cert.issuer.cn:"target.com"

# Look for wildcard certs
ssl.cert.subject.cn:"*.target.com"
```

---

## Shodan CLI

```bash
# Install
pip install shodan

# Initialize with API key
shodan init YOUR_API_KEY

# Search
shodan search "hostname:target.com port:8080"

# Host info
shodan host 1.2.3.4

# Download results
shodan download results "org:Target Corp"

# Parse downloads
shodan parse --fields ip_str,port,data results.json.gz

# Count results
shodan count "hostname:target.com"

# Stats
shodan stats --facets port "hostname:target.com"

# Monitor IPs
shodan alert create target-monitor 192.168.1.0/24
```

---

## Shodan for Bug Bounty Recon

```bash
# Step 1: Find org name
shodan search "ssl.cert.subject.cn:target.com" --fields org | sort | uniq

# Step 2: Find all ASNs
shodan search "org:\"Target Corp\"" --fields asn | sort | uniq

# Step 3: Find all IPs in org
shodan search "org:\"Target Corp\"" --fields ip_str > ips.txt

# Step 4: Find all open ports across org
shodan search "org:\"Target Corp\"" --fields ip_str,port | sort -t , -k2 -n
```

---

## References

- [Shodan.io](https://www.shodan.io/)
- [Shodan Dork Cheatsheet (repo)](https://github.com/jakejarvis/awesome-shodan-queries)
- [Shodan CLI Docs](https://cli.shodan.io/)
- [FOFA](https://fofa.info/) – Chinese alternative to Shodan
- [Censys](https://censys.io/) – Similar search engine, free tier available
