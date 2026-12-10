# MediSlot roadmap

## Planned development period (a plan, not git history)
The brief targeted **1 March – 30 June 2026**. Work actually started on
**10 December 2026**, so that window is in the past. **No commits are
backdated**: git timestamps are the real ones. The table keeps the planned
pacing as a guide to how long each milestone *should* take.

| Milestone | Planned window (original) | Scope | Actual |
|---|---|---|---|
| M0 Setup & decisions | 1–7 Mar | Monorepo, tooling, Docker Compose, CI, ADRs | Done 2026-12-10 |
| M1 Database, auth, roles | 8–21 Mar | Schema, migrations, seed, sessions, RBAC | Done 2026-12-10 |
| M2 Schedules & slots | 22 Mar – 4 Apr | Weekly availability, leave, slot generation, timezones, search | Done 2026-12-10 |
| M3 Booking core & concurrency | 5–25 Apr | Hold/confirm/cancel/reschedule, idempotency, 4 strategies, benchmarks | Done 2026-12-10 |
| M4 Background jobs | 26 Apr – 9 May | Hold expiry, reminders, waitlist, retries, shutdown | Done 2026-12-10 |
| M5 Caching & rate limiting | 10–19 May | Availability cache, invalidation, rate limits, hit-rate measurement | Done 2026-12-10 |
| M6 Frontend | 20 May – 9 Jun | Three dashboards, booking flow, Concurrency Lab | Done 2026-12-10 |
| M7 Load testing | 10–17 Jun | k6 storms, first bottleneck, before/after | Done 2026-12-10 |
| M8 Deployment | 18–25 Jun | Vercel, Render, Neon, Upstash, CI/CD, demo reset | Done 2026-12-10 (code + config; live once accounts exist) |
| M9 Polish | 26–30 Jun | Docs, interview prep, final audit | Done 2026-12-10 |

Rule: stop after each milestone; start the next only after "continue".
