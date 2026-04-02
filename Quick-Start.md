# Quick Start

## Prerequisites

- Node.js 22+
- MySQL 8
- Redis 7+
- Docker (optional, for local MySQL + Redis)

## Setup

```bash
# Clone
git clone https://github.com/prettycolor/hostinginfo.gg.git
cd hostinginfo.gg

# Install
npm install

# Database (MySQL + Redis via Docker)
docker compose -f docker-compose.local.yml up -d

# Configure
cp env.example .env
# Edit .env — see Environment Variables page for full reference

# Migrate
npm run db:migrate

# Run
npm run dev
```

Runs on `http://localhost:20000`.

## Verify it works

1. Open `http://localhost:20000`
2. Create an account (email signup works locally)
3. Scan `google.com` — you should see results from all 11 probes within 10-15 seconds

## Common issues on first run

| Problem | Fix |
|---------|-----|
| MySQL connection refused | Make sure Docker containers are running: `docker ps` |
| Redis ECONNREFUSED | Same — check Docker or point `.env` to your local Redis |
| OAuth callback errors | OAuth only works with configured provider credentials. Email signup works out of the box. |
| PageSpeed probe returns null | Requires a Google PageSpeed API key in `.env`. Other probes work without it. |

## Available commands

```bash
npm run dev           # Dev server with hot reload
npm run build         # Production build
npm run start         # Start production server
npm test              # Run all 44 test suites
npm run test:ui       # Interactive Vitest UI
npm run test:coverage # Coverage report
npm run db:migrate    # Run pending migrations
npm run db:generate   # Generate migration from schema changes
npm run db:studio     # Open Drizzle Studio (database browser)
```
