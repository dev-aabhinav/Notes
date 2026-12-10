# `apps/worker/src/env.ts`

Zod-validated worker config, same pattern as the API's `config/env.ts`:
`DATABASE_URL`, `REDIS_URL` (URL with protocol check), `DEFAULT_TIMEZONE`,
`SLOT_HORIZON_DAYS` (coerced number 1–90), optional `MAILPIT_URL`,
`EMAIL_FROM` (valid email). Fails at startup with a readable list, instead of
on the first job. `source` parameter so tests can pass a plain object.

## M8 additions (Redis command budget)
| Variable | Default | Production | Meaning |
| --- | --- | --- | --- |
| `WORKER_DRAIN_DELAY` | 5 s | 300 | How long an idle worker blocks on Redis before asking again |
| `WORKER_STALLED_INTERVAL` | 30 s | 300 | How often to look for jobs whose worker died |
| `SWEEP_EVERY` | 60 s | 300 | Safety-net sweep for expired holds/offers |
| `WORKER_DB_POOL_MAX` | 5 | 3 | Postgres connections for jobs |

Measured (bench/results/2026-12-10-redis-idle-worker-commands.md): idle
worker ~9.1 commands/s with defaults → ~1.2/s with production values.
Upstash free = 500K/month → ~116 awake hours. Trade-off: a crashed job is
noticed after up to 5 min instead of 30 s; holds still expire on time
because expiry is checked with `expires_at` in SQL, and new jobs wake a blocked worker instantly.
