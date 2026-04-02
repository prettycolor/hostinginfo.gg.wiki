# Tech Stack

| Layer | Technology | Version |
|-------|-----------|:---:|
| **Frontend** | React, TypeScript, Vite, Tailwind CSS | 19, 5.7, 6.4, 3.4 |
| **UI** | Radix UI, Lucide, Framer Motion, GSAP | Latest |
| **3D** | Three.js, React Three Fiber, Drei | 0.182 |
| **Charts** | Recharts | 3.6 |
| **Backend** | Express, Node.js | 5.1, 22+ |
| **Database** | MySQL 8, Drizzle ORM | 8.0, 0.44 |
| **Cache** | Redis, ioredis | 7+, 5.9 |
| **Auth** | JWT, Passport.js, bcryptjs | — |
| **Email** | Nodemailer | 7.0 |
| **Testing** | Vitest, Testing Library | 3.2, 16.1 |
| **CI** | GitHub Actions | — |

## Why these choices

**React 19 + Vite 6** — Fast HMR during development, and the scan results page has a lot of interactive state (expandable sections, filter panels, chart toggles). React handles that well. Vite because the DX is better than Webpack for a project this size.

**Express 5** — The intelligence engine does a lot of parallel async work (11 probes at once). Express 5's native async error handling cleans up the route code compared to v4. Every route group has its own error boundary.

**MySQL 8 + Drizzle** — The schema is relational (users → scans → results → alerts → monitoring schedules). Drizzle gives us type-safe queries without the weight of Prisma. The schema is 2,036 lines across 30 migration files.

**Redis** — Caches scan results (domains get re-scanned by multiple users), rate limiting state, and session data. Cache-aside pattern with configurable TTLs per scan type.

**Three.js** — The leaderboard has a 3D chaos emerald visualization for top-ranked users. It's a small surface area but it's the first thing people notice.

**Vitest** — 44 test suites. Co-located with source code for the probe modules, separate `tests/` directory for integration tests. Vitest because it shares Vite's transform pipeline, so there's no config drift between dev and test.
