# System Architecture

Five layers, each with clear boundaries.

```mermaid
flowchart TB
    subgraph CLIENT["Client Layer"]
        PAGES["37 pages"]
        COMPS["163 React components"]
        THREE["Three.js 3D leaderboard"]
        CHARTS["Recharts visualizations"]
    end

    subgraph API["API Layer"]
        ROUTES["25 Express route groups"]
        MW["Middleware stack"]
    end

    subgraph MW_DETAIL["Middleware"]
        HELMET["Helmet security headers"]
        RL["Rate limiter"]
        SSRF["SSRF protection"]
        CORS_M["CORS"]
        SESSION["Session + JWT validation"]
    end

    subgraph ENGINE["Intelligence Engine"]
        PROBES["11 probe modules"]
        FUSION["Evidence fusion"]
        CONF["Confidence scoring"]
        POSTURE["Security posture score"]
    end

    subgraph DATA["Data Layer"]
        DB[(MySQL 8)]
        REDIS[(Redis)]
        CRON["Cron scheduler"]
        EMAIL["Nodemailer"]
    end

    CLIENT -->|HTTP| API
    API --> MW_DETAIL
    MW_DETAIL --> ENGINE
    ENGINE --> FUSION --> CONF --> POSTURE
    POSTURE --> DATA
    CRON -->|scheduled scans| ENGINE
    CRON -->|alerts| EMAIL

    style CLIENT fill:#0EA5E910,stroke:#0EA5E9
    style API fill:#3B82F610,stroke:#3B82F6
    style MW_DETAIL fill:#3B82F608,stroke:#3B82F6,stroke-dasharray:4
    style ENGINE fill:#6366F110,stroke:#6366F1
    style DATA fill:#10B98110,stroke:#10B981
```

## Client layer

React 19 with TypeScript, bundled by Vite 6. 37 pages covering the scan flow, dashboard, domain management, monitoring setup, profile/settings, and the gamification system (leaderboard, avatars, achievements).

The UI leans on Radix primitives for accessibility, Tailwind for styling, Framer Motion for transitions, and Three.js for the 3D leaderboard visualization.

## API layer

Express 5 with 25 route groups. Every route goes through the middleware stack: Helmet headers, CORS, rate limiting, SSRF protection, and JWT session validation. Routes are organized by domain (scan, auth, monitoring, gamification, admin).

## Intelligence engine

This is where the work happens. When a scan runs, 11 probe modules fire in parallel. Each probe returns structured evidence. The evidence fusion layer merges overlapping signals (e.g., DNS records and HTTP headers both indicating the same CDN) and the confidence scorer weights each signal by source reliability.

The output is a single security posture score that summarizes TLS health, email auth compliance, header security, threat status, and infrastructure attribution.

See [[Intelligence Engine]] for the full breakdown.

## Data layer

MySQL 8 with Drizzle ORM (2,036-line schema, 30 migration files). Redis handles caching (scan results, rate limit counters, session data). Cron jobs run scheduled monitoring scans and dispatch email alerts via Nodemailer.

## Request flow for a scan

```mermaid
sequenceDiagram
    participant U as User
    participant API as Express API
    participant RL as Rate Limiter
    participant E as Intelligence Engine
    participant P as 11 Probes (parallel)
    participant F as Evidence Fusion
    participant DB as MySQL
    participant C as Redis Cache

    U->>API: POST /api/scan { domain }
    API->>RL: Check rate limit
    RL-->>API: Allowed
    API->>C: Check cache for domain
    alt Cache hit
        C-->>API: Return cached result
        API-->>U: Scan result (cached)
    else Cache miss
        API->>E: Run scan
        E->>P: Fire all 11 probes in parallel
        P-->>E: Probe results
        E->>F: Merge evidence
        F-->>E: Confidence-weighted score
        E->>DB: Store scan result
        E->>C: Cache result
        E-->>API: Scan result
        API-->>U: Scan result (fresh)
    end
```
