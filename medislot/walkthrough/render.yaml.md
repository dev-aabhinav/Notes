# `render.yaml` (M8): the Render Blueprint

Infrastructure as code: Render reads this file (New → Blueprint) and creates
the service with these settings, so the setup is reviewable in Git instead of clicks.

| Line | Why |
| --- | --- |
| `type: web`, `runtime: docker`, `plan: free` | A web service built from our Dockerfile, free plan (0.1 CPU / 512 MB, sleeps after 15 idle min) |
| `region: singapore` | Same region as Neon and Upstash: every query is a short hop (each request makes several) |
| `dockerCommand: node apps/worker/src/all-in-one.ts` | API + worker in one container (no free workers) |
| `healthCheckPath: /api/health/live` | Render restarts/holds deploys on this. `/live` not `/ready`: restarting doesn't fix a Redis outage |
| `autoDeployTrigger: 'off'` | Only CI deploys (after checks + migrations). Quoted because YAML would read bare `off` as the boolean false |
| `DATABASE_URL`, `REDIS_URL`: `sync: false` | Secrets: Render asks for them in the dashboard once; never in Git |
| `TRUST_PROXY_HOPS: 2` | Browser → Vercel → Render's router → us. Not verified yet on the live site (DEPLOYMENT.md says how) |
| `WEB_CONCURRENCY: 1`, `DB_POOL_MAX: 5`, `WORKER_DB_POOL_MAX: 3` | 0.1 CPU = one process; ~8 connections total |
| `WORKER_DRAIN_DELAY/STALLED_INTERVAL/SWEEP_EVERY: 300` | Redis command budget (Upstash free 500K/month) |

*Clinic analogy:* the written lease for the clinic room: size, location, opening rules, and which keys the landlord hands over in person.
