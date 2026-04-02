# Gamification System

The primary users are GoDaddy sales reps learning infrastructure concepts. Scanning domains and reading results is more engaging when there's progression — so the app has an XP economy, levels, avatars, and a leaderboard.

## XP Economy

Users earn XP by scanning domains. The amount depends on what they do:

| Action | XP | Why |
|--------|:---:|-----|
| First scan of a domain | 100 | Encourages exploring new domains |
| Re-scan of a domain | 25 | Still useful for monitoring, but less XP |
| Claiming a domain (DNS TXT verification) | 250 | Proves they understand DNS |
| Setting up monitoring | 150 | Shows they're thinking about ongoing checks |
| Completing a streak (7 consecutive days) | 500 | Builds the habit |

XP is awarded via `award-scan-xp.ts`, which checks for duplicate scans and applies cooldowns.

## Levels

50 levels with exponential XP curves. Early levels come fast to keep new users engaged. Later levels slow down.

| Level Range | Tier | XP per Level |
|:-----------:|------|:---:|
| 1–10 | Bronze | ~100–500 |
| 11–20 | Silver | ~500–1,500 |
| 21–30 | Gold | ~1,500–4,000 |
| 31–40 | Platinum | ~4,000–10,000 |
| 41–50 | Diamond | ~10,000–25,000 |

## Avatars

76 avatar images across 5 rarity tiers. Users unlock new avatars as they level up.

| Tier | Count | Unlock |
|------|:---:|--------|
| Common | 25 | Levels 1–10 |
| Uncommon | 20 | Levels 11–20 |
| Rare | 15 | Levels 21–30 |
| Epic | 10 | Levels 31–40 |
| Legendary | 6 | Levels 41–50 |

Avatar selection is deduplicated (`avatar-dedupe.ts`) so two users at the same level see different options.

## Leaderboard

The leaderboard page shows top users ranked by XP. The top 3 get a 3D chaos emerald visualization built with Three.js + React Three Fiber.

The leaderboard is scoped — users see their rank among all users, but the 3D treatment only renders for the current top 3 to keep the page performant.

## Streaks

`streaks.ts` tracks consecutive daily scans. A streak resets if a user misses a calendar day. The streak counter shows on the dashboard and hitting 7 days triggers the bonus XP award.
