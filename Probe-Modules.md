# Probe Modules

11 modules, each responsible for one type of domain intelligence. They all run in parallel during a scan and return structured evidence to the [[Intelligence Engine|evidence fusion layer]].

```mermaid
flowchart LR
    DOMAIN[Domain Input] --> PAR{Parallel Execution}
    PAR --> DNS[DNS Resolver<br/>+ MX/SPF/DKIM]
    PAR --> TLS[TLS Validator<br/>+ Chain Audit]
    PAR --> WHOIS_P[WHOIS Parser<br/>+ RDAP Client]
    PAR --> ASN_P[ASN Detector<br/>+ IP→Network]
    PAR --> WAF_P[WAF Fingerprint<br/>+ CDN Headers]
    PAR --> INFRA_P[Infra Attribution<br/>+ Tech Stack]
    PAR --> EMAIL_P[Email Security<br/>+ SPF/DKIM/DMARC]
    PAR --> PERF_P[PageSpeed<br/>+ Core Web Vitals]
    PAR --> SAFE_P[Safe Browsing<br/>+ Threat Intel]
    PAR --> TECH_P[Technology<br/>Detection]
    PAR --> CDN_P[CDN Detection<br/>+ Header Analysis]

    DNS & TLS & WHOIS_P & ASN_P & WAF_P & INFRA_P & EMAIL_P & PERF_P & SAFE_P & TECH_P & CDN_P --> FUSION[Evidence Fusion]

    style PAR fill:#3B82F610,stroke:#3B82F6
    style FUSION fill:#6366F110,stroke:#6366F1
```

## Module index

| # | Module | File | What it does | External dependency |
|:---:|--------|------|-------------|:---:|
| 1 | **[[Probe DNS]]** | `domain-analyzer.ts` | A, AAAA, MX, TXT, CNAME, NS records + SPF/DKIM extraction | None |
| 2 | **[[Probe TLS]]** | `tls-certificate.ts` | Certificate chain, cipher suites, protocol version, expiry | None |
| 3 | **[[Probe Email Security]]** | `domain-analyzer.ts` | SPF alignment, DKIM validation, DMARC policy parsing | None |
| 4 | **[[Probe WHOIS]]** | `whois/` | Raw WHOIS protocol + RDAP, registrar inference | None |
| 5 | **[[Probe WAF]]** | `firewall-intelligence.ts` | WAF vendor detection from response headers | None |
| 6 | **[[Probe CDN]]** | `infrastructure-attribution.ts` | CDN provider identification from headers + DNS | None |
| 7 | **[[Probe ASN]]** | `asn-detector.ts` | IP-to-ASN resolution, network owner identification | None |
| 8 | **[[Probe Infrastructure]]** | `infrastructure-attribution.ts` | Hosting provider, tech stack detection | None |
| 9 | **[[Probe Performance]]** | `performance-scan-jobs.ts` | PageSpeed mobile + desktop, LCP, FID, CLS, TTFB | Google API key |
| 10 | **[[Probe Safe Browsing]]** | `safe-browsing.ts` | Malware/phishing flags from Google Safe Browsing | Google API key |
| 11 | **[[Probe Technology Detection]]** | `domain-analyzer.ts` | Framework, CMS, analytics, and library detection | None |

> [!NOTE]
> 9 of 11 probes work with zero external API keys. Only Performance and Safe Browsing require Google API credentials. Without them, those probes return null and the overall score adjusts weights accordingly.
