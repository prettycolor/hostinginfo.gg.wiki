# API Reference

25 route groups on Express 5. All routes except auth endpoints require a valid JWT access token.

## Route groups

| Group | Base Path | Auth | Purpose |
|-------|-----------|:---:|---------|
| **scan** | `/api/scan` | Yes | Run a new domain scan |
| **scans** | `/api/scans` | Yes | List user's scan history |
| **scan-history** | `/api/scan-history` | Yes | Filtered scan history (7/30/90 days) |
| **intelligence** | `/api/intelligence` | Yes | Raw intelligence engine output |
| **domains** | `/api/domains` | Yes | Claimed domains, DNS verification |
| **monitoring** | `/api/monitoring` | Yes | Monitoring schedules CRUD |
| **alerts** | `/api/alerts` | Yes | Alert history and preferences |
| **reports** | `/api/reports` | Yes | PDF report generation and download |
| **auth** | `/api/auth` | No | Login, signup, OAuth, refresh, logout |
| **profile** | `/api/profile` | Yes | User profile, avatar, settings |
| **leveling** | `/api/leveling` | Yes | Current level, XP, next level threshold |
| **avatars** | `/api/avatars` | Yes | Available avatars, unlock status |
| **favorites** | `/api/favorites` | Yes | Saved domain favorites |
| **filter-presets** | `/api/filter-presets` | Yes | Saved scan history filters |
| **insights** | `/api/insights` | Yes | Aggregated scan insights for dashboard |
| **recommendations** | `/api/recommendations` | Yes | Security improvement suggestions |
| **seo-checklist** | `/api/seo-checklist` | Yes | SEO-related checks from scan data |
| **inventory** | `/api/inventory` | Yes | User's domain inventory view |
| **download** | `/api/download` | Yes | Export scan data (CSV, JSON) |
| **health** | `/api/health` | No | Server health check |
| **cache** | `/api/cache` | Admin | Cache management |
| **admin** | `/api/admin` | Admin | Admin operations |
| **debug** | `/api/debug` | Admin | Debug endpoints (dev only) |
| **test** | `/api/test` | Dev | Test utilities (dev only) |
| **create-test-user** | `/api/create-test-user` | Dev | Seed test accounts (dev only) |

## Scan endpoint

The main endpoint. Everything else flows from this.

```
POST /api/scan
Body: { "domain": "example.com" }

Response: {
  "id": 1234,
  "domain": "example.com",
  "securityScore": 78.5,
  "tls": { ... },
  "dns": { ... },
  "email": { ... },
  "waf": { ... },
  "performance": { ... },
  "whois": { ... },
  "asn": { ... },
  "safeBrowsing": { ... },
  "infrastructure": { ... },
  "confidence": { ... },
  "scannedAt": "2026-04-02T..."
}
```

> [!NOTE]
> Scans are cached by domain. If another user scanned the same domain within the cache TTL, you get the cached result instantly. Fresh scans take 8-15 seconds depending on how responsive the target domain is.

## Rate limits

| Endpoint | Limit | Window |
|----------|:---:|:---:|
| `POST /api/scan` | 10 | 1 minute |
| `POST /api/auth/login` | 5 | 15 minutes |
| `POST /api/auth/register` | 3 | 1 hour |
| `POST /api/auth/password-reset` | 3 | 1 hour |
| Everything else | 60 | 1 minute |

Rate limits are per-IP, tracked in Redis.
