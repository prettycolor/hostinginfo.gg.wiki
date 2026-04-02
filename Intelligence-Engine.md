# Intelligence Engine

The intelligence engine is the core of hostinginfo.gg. It coordinates 11 probe modules, merges their outputs through evidence fusion, and produces a confidence-weighted security posture score.

## How a scan works

1. **Domain normalization** — strips protocol, trailing slashes, validates format (`normalize-domain.ts`)
2. **Parallel probe execution** — all 11 probes fire simultaneously via `Promise.allSettled`
3. **Evidence collection** — each probe returns structured evidence with a source tag and raw confidence
4. **Evidence fusion** — overlapping signals from different probes get merged (`evidence-fusion.ts`)
5. **Confidence scoring** — each fused signal gets weighted by source reliability (`confidence-scorer.ts`)
6. **Security posture scoring** — the weighted signals produce a composite score (`security-posture-scoring.ts`)
7. **Report generation** — results get transformed into the client-facing format (`intelligence-report-transform.ts`)

## Evidence fusion

The key insight: multiple independent sources confirming the same fact is higher confidence than a single source.

```mermaid
flowchart LR
    DNS["DNS probe says:<br/>CNAME → cloudflare"] --> FUSION
    HDR["HTTP probe says:<br/>cf-ray header present"] --> FUSION
    ASN_P["ASN probe says:<br/>AS13335 (Cloudflare)"] --> FUSION

    FUSION["Evidence Fusion<br/>3 independent sources"] --> RESULT["CDN: Cloudflare<br/>Confidence: 0.97"]

    style FUSION fill:#6366F110,stroke:#6366F1
    style RESULT fill:#10B98110,stroke:#10B981
```

When the DNS probe, HTTP header probe, and ASN probe all independently indicate Cloudflare, the fused confidence approaches 1.0. If only the HTTP headers indicate it, confidence drops to ~0.6 because response headers can be spoofed.

## Confidence scoring

Not all evidence sources are equally reliable:

| Source | Reliability Weight | Why |
|--------|:---:|-----|
| DNS records (authoritative) | 0.95 | Hard to spoof, set by domain owner |
| TLS certificate chain | 0.90 | Cryptographically verified |
| ASN/IP attribution | 0.85 | IP→ASN mapping is authoritative |
| WHOIS/RDAP data | 0.80 | Registrar data, but can be privacy-masked |
| HTTP response headers | 0.60 | Can be stripped, spoofed, or proxied |
| HTML content analysis | 0.40 | Easily manipulated |

## Security posture score

The final score is a weighted composite across five categories:

```mermaid
pie title Security Posture Score Components
    "TLS Health" : 25
    "Email Auth (SPF/DKIM/DMARC)" : 25
    "Security Headers" : 20
    "Threat Status" : 20
    "Infrastructure Hygiene" : 10
```

Each category has its own sub-scoring logic:
- **TLS Health** — cert validity, chain completeness, cipher strength, protocol version
- **Email Auth** — SPF alignment, DKIM signature, DMARC policy strength
- **Security Headers** — presence and correctness of CSP, HSTS, X-Frame-Options, etc.
- **Threat Status** — Safe Browsing flags, known malware indicators
- **Infrastructure Hygiene** — proper DNS config, no dangling records, CDN/WAF presence

## Libraries

| Library | File | Role |
|---------|------|------|
| Domain Analyzer | `domain-analyzer.ts` | Orchestrates the full scan pipeline |
| Evidence Fusion | `evidence-fusion.ts` | Merges signals from all probes |
| Confidence Scorer | `confidence-scorer.ts` | Weights each signal by source reliability |
| Security Posture | `security-posture-scoring.ts` | Produces the composite score |
| Security Scorer | `security-scorer.ts` | Sub-scoring for individual categories |
| Report Transform | `intelligence-report-transform.ts` | Converts engine output to client format |
| Ownership Correlation | `ownership-correlation.ts` | Links WHOIS, DNS, and infra to same entity |
| Comprehensive Report | `comprehensive-report.ts` | Full PDF report generation |
