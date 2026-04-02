# Environment Variables

Copy `env.example` to `.env` and fill in the values. The app won't start without the required ones.

## Required

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | MySQL connection string |
| `REDIS_URL` | Redis connection string |
| `JWT_SECRET` | Secret for signing access tokens |
| `JWT_REFRESH_SECRET` | Secret for signing refresh tokens |
| `SESSION_SECRET` | Express session secret |

## OAuth Providers (optional — email signup works without these)

| Variable | Provider |
|----------|---------|
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | GitHub OAuth |
| `APPLE_CLIENT_ID` / `APPLE_CLIENT_SECRET` | Apple Sign In |
| `MICROSOFT_CLIENT_ID` / `MICROSOFT_CLIENT_SECRET` | Microsoft OAuth |

## External APIs (optional — probes degrade gracefully without these)

| Variable | Purpose | Without it |
|----------|---------|-----------|
| `GOOGLE_PAGESPEED_API_KEY` | PageSpeed Insights probe | Performance probe returns null |
| `GOOGLE_SAFE_BROWSING_API_KEY` | Safe Browsing threat check | Threat intel probe skipped |

## Email (optional — needed for alerts and password reset)

| Variable | Purpose |
|----------|---------|
| `SMTP_HOST` | SMTP server hostname |
| `SMTP_PORT` | SMTP port (587 for TLS) |
| `SMTP_USER` | SMTP username |
| `SMTP_PASS` | SMTP password |
| `EMAIL_FROM` | Sender address for alerts |

## Application

| Variable | Default | Purpose |
|----------|:---:|---------|
| `PORT` | `20000` | Server port |
| `NODE_ENV` | `development` | Environment |
| `CORS_ORIGIN` | `http://localhost:20000` | Allowed CORS origin |
