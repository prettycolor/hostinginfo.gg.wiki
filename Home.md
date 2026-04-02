![hostinginfo.gg](images/wiki-banner.png)

Point it at a domain. It pulls back the full picture — hosting provider, CDN, WAF, TLS config, email authentication, DNS records, performance scores, and threat intel. Everything gets combined into a single confidence-weighted security score.

Built for GoDaddy inbound sales to train new reps on DNS, hosting, and security diagnostics.

---

### Quick Navigation

| | Section | What you'll find |
|:---:|---------|-----------------|
| 🏗️ | **[[System Architecture]]** | Full stack diagram, how the layers connect |
| 🔍 | **[[Intelligence Engine]]** | How 11 probes run in parallel and fuse into one score |
| 🧩 | **[[Probe Modules]]** | Deep dive on each of the 11 scanning modules |
| 🔐 | **[[Authentication]]** | OAuth flow with 5 providers, JWT, session management |
| 🎮 | **[[Gamification System]]** | XP economy, 50 levels, 76 avatars, leaderboard |
| 📡 | **[[Monitoring]]** | Scheduled scans, email alerts, PDF reports |
| 🧪 | **[[Testing Strategy]]** | 44 test suites across all modules |
| 🚀 | **[[Quick Start]]** | Clone to running in 5 commands |

---

### Architecture at a Glance

```mermaid
flowchart TB
    subgraph CLIENT["Client Layer — 37 pages, 163 components"]
        UI[React 19 + TypeScript + Vite 6]
        VIS[Three.js + Recharts + Framer Motion]
    end

    subgraph API["API Layer — 25 route groups"]
        EXPRESS[Express 5]
        AUTH_M[Passport.js + JWT]
        RATE[Rate Limiting + SSRF Protection]
    end

    subgraph ENGINE["Intelligence Engine — 39 libraries"]
        direction LR
        DNS[DNS Resolver]
        TLS[TLS Validator]
        WHOIS_M[WHOIS Parser]
        ASN[ASN Detector]
        WAF[WAF Fingerprint]
        INFRA[Infra Attribution]
        EMAIL_S[Email Security]
        PERF[PageSpeed]
        SAFE[Safe Browsing]
        TECH[Tech Detection]
        CDN_M[CDN Detection]
    end

    subgraph FUSION["Evidence Fusion"]
        CONF[Confidence Scorer]
        SCORE[Security Posture Score]
    end

    subgraph DATA["Data Layer"]
        DB[(MySQL 8 · Drizzle ORM)]
        CACHE[(Redis)]
        CRON[Cron Jobs + Alerts]
    end

    CLIENT --> API
    API --> ENGINE
    ENGINE --> FUSION
    FUSION --> DATA
    API --> AUTH_M
    API --> RATE
    CRON --> ENGINE

    style CLIENT fill:#0EA5E910,stroke:#0EA5E9,stroke-width:1
    style API fill:#3B82F610,stroke:#3B82F6,stroke-width:1
    style ENGINE fill:#6366F110,stroke:#6366F1,stroke-width:1
    style FUSION fill:#8B5CF610,stroke:#8B5CF6,stroke-width:1
    style DATA fill:#10B98110,stroke:#10B981,stroke-width:1
```

---

### By the Numbers

| Metric | Count |
|--------|:---:|
| Pages | 37 |
| React Components | 163 |
| API Route Groups | 25 |
| Server Libraries | 39 |
| Probe Modules | 11 |
| Test Suites | 44 |
| DB Schema Lines | 2,036 |
| Migration Files | 30 |
| OAuth Providers | 5 |
| Avatar Images | 76 |
