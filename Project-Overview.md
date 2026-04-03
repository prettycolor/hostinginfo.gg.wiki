# Project Overview

hostinginfo.gg is a domain security and performance scanner. You give it a domain, it runs 11 probe modules in parallel, and you get back a full breakdown of the hosting stack — who's serving it, how it's protected, whether the email auth is set up right, and how fast it loads.

The results from each probe feed into an evidence fusion engine that weights signals by source reliability and produces a single composite security score. That score tells you, at a glance, whether a domain has its infrastructure together or not.

## Who uses it

Anyone who needs to understand a domain's infrastructure quickly. Sales teams use it to qualify prospects. Engineers use it to audit configs. The scan results break down everything from TLS certificates to email auth without needing to run separate tools.

## What it scans

| Capability | What it analyzes |
|-----------|-----------------|
| **SSL/TLS** | Certificate chain, cipher suites, expiry dates, grade |
| **DNS** | A, AAAA, MX, TXT, CNAME, NS + propagation |
| **Email Auth** | SPF, DKIM, DMARC pass/fail with per-record scoring |
| **WAF/CDN** | Fingerprints vendor from response headers |
| **Performance** | PageSpeed (mobile + desktop), LCP, FID, CLS, TTFB |
| **Infrastructure** | ASN lookup, hosting provider, tech stack detection |
| **WHOIS/RDAP** | Registrar, registration date, expiry |
| **Threat Intel** | Google Safe Browsing malware/phishing flags |
| **Monitoring** | Scheduled scans, email alerts, monthly PDF reports |

## What makes it different

Most domain scanners give you a raw data dump. hostinginfo.gg combines signals through an evidence fusion layer that weights each source by reliability. A DNS record and a response header both saying "Cloudflare" is higher confidence than just one signal. That's the confidence scoring system — it doesn't just detect, it quantifies how sure it is.

The gamification layer (XP, levels, avatars, leaderboard) exists because the primary users are sales reps learning infrastructure concepts. Scanning domains and seeing results is more engaging when there's progression.

## Key stats

- **39 server libraries** powering the intelligence engine
- **11 probe modules** running in parallel per scan
- **44 test suites** covering probes, auth, scoring, and UI
- **2,036-line database schema** across 30 migrations
- **5 OAuth providers** (Google, GitHub, Apple, Microsoft, email)
- **76 avatar images** across 5 rarity tiers
- **37 pages** in the React frontend
