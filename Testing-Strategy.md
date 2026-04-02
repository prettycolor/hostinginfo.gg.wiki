# Testing Strategy

44 test suites across the full stack. Vitest as the runner, Testing Library for component tests.

## Test breakdown

| Category | Suites | What they cover |
|----------|:---:|-----------------|
| **Probe modules** | 12 | Each probe's parsing, edge cases, and error handling |
| **Intelligence engine** | 6 | Evidence fusion, confidence scoring, security posture calculation |
| **Auth flows** | 5 | Login, signup, OAuth callbacks, token refresh, password reset |
| **API routes** | 8 | Request validation, response shape, error codes |
| **UI components** | 7 | Scan results display, dashboard, filter panels |
| **Gamification** | 3 | XP awards, level calculation, avatar assignment |
| **Utilities** | 3 | Domain normalization, rate limiting, cache behavior |

## Running tests

```bash
npm test              # All 44 suites
npm run test:ui       # Vitest interactive UI
npm run test:coverage # Coverage report
npm test -- --watch   # Watch mode during development
```

## How tests are organized

Probe tests live next to the probe code. Everything else is in the `tests/` directory:

```
src/server/lib/
├── tls-certificate.ts
├── tls-certificate.test.ts      ← co-located probe test
├── asn-detector.ts
├── asn-detector.test.ts          ← co-located probe test
tests/
├── auth/                         ← auth flow tests
├── api/                          ← route tests
├── ui/                           ← component tests
├── scoring/                      ← engine tests
└── gamification/                 ← XP + level tests
```

## What the probe tests actually check

Each probe test covers:
- **Happy path** — well-formed input produces expected output
- **Malformed input** — garbage domains, unreachable hosts, timeout scenarios
- **Edge cases** — domains with unusual configs (no MX records, expired certs, privacy-masked WHOIS)
- **Parsing accuracy** — raw protocol responses get parsed into the right structure

Example: the WHOIS test suite includes raw WHOIS responses from 15 different registrars because every registrar formats their output differently. The parser has to handle all of them.

## CI

GitHub Actions runs the full suite on every push and PR. The workflow:

1. Install dependencies
2. Start MySQL + Redis (service containers)
3. Run migrations
4. Run all 44 suites
5. Upload coverage report

Tests must pass before merging. No exceptions.
