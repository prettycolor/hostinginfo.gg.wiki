# Monitoring

Users can set up automated scans for any domain they've previously scanned. The system runs those scans on a schedule, compares results to the last run, and sends alerts when something changes.

## How it works

1. User goes to a domain's page and clicks "Enable Monitoring"
2. They pick a frequency (daily, weekly, monthly) and what to watch (TLS expiry, DNS changes, email auth changes, performance regression)
3. A cron job (`job-scheduler.ts`) picks up scheduled scans and runs them through the same [[Intelligence Engine]]
4. If the new scan differs from the last one on any watched metric, an alert fires
5. Alerts go out via email (Nodemailer) with a diff of what changed

## Alert types

| Alert | Triggers when |
|-------|--------------|
| **TLS Expiry** | Certificate expires within 30/14/7 days |
| **TLS Change** | Certificate issuer or chain changes |
| **DNS Change** | Any A, AAAA, MX, NS, or CNAME record changes |
| **Email Auth Degradation** | SPF, DKIM, or DMARC goes from pass → fail |
| **Security Header Removal** | A previously-present security header disappears |
| **Performance Drop** | PageSpeed score drops by more than 15 points |
| **Threat Flag** | Domain appears on Safe Browsing blocklist |
| **WAF/CDN Change** | Detected WAF or CDN provider changes |

## Monthly PDF reports

`comprehensive-report.ts` generates a PDF report for each monitored domain at the end of each month. The report includes:

- Security posture score trend (30-day chart)
- TLS certificate status and expiry countdown
- Email authentication summary
- DNS record snapshot
- Performance trend (PageSpeed mobile + desktop)
- Any alerts triggered during the month

## Cron architecture

```mermaid
flowchart LR
    CRON[Cron Scheduler] -->|"every hour"| CHECK{Any scans due?}
    CHECK -->|yes| BATCH[Batch Queue]
    BATCH --> ENGINE[Intelligence Engine]
    ENGINE --> DIFF{Compare to last scan}
    DIFF -->|changed| ALERT[Send email alert]
    DIFF -->|unchanged| LOG[Log: no change]
    ALERT --> DB[(Store alert record)]

    style CRON fill:#10B98110,stroke:#10B981
    style ENGINE fill:#6366F110,stroke:#6366F1
```

Scans are batched (`batch-queue.ts`) to avoid hammering external services. The queue processes 5 domains at a time with a 2-second delay between batches.
