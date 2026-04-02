# Troubleshooting

## Scan returns partial results

Some probes depend on the target domain responding. If a domain blocks WHOIS queries or doesn't have MX records, those probes return null. This is expected — the scoring system adjusts weights for missing data.

Check the `confidence` field in the scan response. Low confidence on a specific probe usually means the data source was unavailable, not that the scanner is broken.

## OAuth login redirects to an error page

OAuth providers require exact redirect URIs. If you're running locally, make sure your OAuth app configuration points to `http://localhost:20000/api/auth/{provider}/callback`. The port matters — if you changed `PORT` in `.env`, the callback URL needs to match.

## MySQL connection refused

```
Error: connect ECONNREFUSED 127.0.0.1:3306
```

Either MySQL isn't running, or the credentials in `.env` don't match. If you're using Docker:

```bash
docker ps                         # Check containers are up
docker logs hostinginfo-mysql     # Check MySQL logs
```

## Redis ECONNREFUSED

Same pattern as MySQL. Check that Redis is running and the `REDIS_URL` in `.env` is correct.

```bash
redis-cli ping    # Should return PONG
```

## PageSpeed probe returns null

The Performance probe requires `GOOGLE_PAGESPEED_API_KEY` in `.env`. Without it, the probe is skipped. Get a free key from [Google Cloud Console](https://console.cloud.google.com/apis/credentials) and enable the PageSpeed Insights API.

## Tests fail with "table doesn't exist"

Migrations haven't run. Run `npm run db:migrate` before running tests. The test suite expects the full schema to be in place.

## Rate limited during development

The rate limiter uses Redis. During local development, you can flush it:

```bash
redis-cli FLUSHDB    # Clears rate limit counters (dev only)
```

Or increase limits temporarily in `.env`. Don't ship relaxed limits to production.

## SSRF protection blocking legitimate scans

The SSRF protection module (`ssrf-protection.ts`) blocks requests to private IP ranges (127.0.0.0/8, 10.0.0.0/8, 192.168.0.0/16, etc.). If a domain resolves to a private IP, the scan will be blocked. This is by design — it prevents the scanner from being used to probe internal networks.

## Email alerts not sending

Check the SMTP configuration in `.env`. The email service needs a working SMTP server. For local development, you can use a service like Mailtrap or set `SMTP_HOST=smtp.gmail.com` with an app password.
