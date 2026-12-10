# M8: Deployment (free plans, CI/CD, nightly demo reset)

**Code:** dev-aabhinav/medislot `72c406c` · **Tests:** 257 Vitest + 12 Playwright ·
**Status:** everything is ready to deploy. Going live needs the free accounts (Neon, Upstash, Render, Vercel) and GitHub secrets listed in `docs/DEPLOYMENT.md`. Live site: **not deployed yet**, so nothing on it is measured yet.

## What we built and why
- **Topology:** Vercel (React app, `/api` rewrite) → one Render free web
  service (Docker: API + worker) → Neon Postgres + Upstash Redis, all in Singapore.
- **all-in-one.ts + shutdown hooks:** Render has no free workers, so the
  worker runs inside the API container, exactly one however many API
  processes, and finishes its current job on SIGTERM.
- **Redis command budget:** measured an idle worker at ~9.1 commands/s with
  BullMQ defaults (Upstash free = 500K/month: gone in under a day if always
  awake); new settings bring it to ~1.2/s (~116 awake hours/month).
- **CI/CD:** deploy job after check + e2e + docker: migrate → Render deploy hook → wait for the
  commit on `/live` → Vercel prebuilt deploy → smoke test through the public URL.
- **Nightly demo reset** (GitHub Actions, 03:00 IST), with a confirmation phrase.
- **Docs:** DEPLOYMENT.md (limits with dates and sources, env vars, setup steps, costs), RUNBOOK.md (symptom → check → fix), ADR 0021.
- **Demo GIF** in the README, recorded locally with fake data (patient booking + Lab with 500 requests).

*Clinic analogy:* we rented the clinic rooms (free plans), wrote the lease
(render.yaml), put a front desk at the entrance that passes questions to the
back (Vercel rewrite), hired an inspector who signs off every renovation before
reopening (CI deploy + smoke test), a night cleaner (demo reset), and pinned
the laminated "what to do if" sheet behind the desk (RUNBOOK).

## Key decisions (ADR 0021)
1. Worker in the API container (free) instead of a paid worker service; same image, one command to split later.
2. Vercel rewrite → same origin → the M1 cookie design is untouched (no CORS, SameSite=Lax).
3. Neon **direct** connection: our code relies on session state (timezone per connection, session advisory lock in the Lab), which PgBouncer transaction pooling breaks.
4. Measure the Redis budget before choosing settings.
5. CI-only deploys, ordered: migrations first (so they must be additive), API, wait, frontend, smoke test.
6. Reset from GitHub Actions, not the worker (asleep at night).

## Trade-offs
- Cold start ~1 min after 15 idle minutes; first request is slow.
- 0.1 CPU shared by API and jobs: fine for a demo; the M7 numbers do not apply to this plan.
- Busy demo could exhaust Upstash's monthly commands → logins stop until reset (RUNBOOK options).
- Crashed jobs are noticed after up to 5 min (stalled check 300 s) instead of 30 s.
- `TRUST_PROXY_HOPS=2` reasoned, not yet verified on the live proxies.
- Vercel Hobby is non-commercial only: fine for a portfolio demo.

## How to run
Local all-in-one: `DATABASE_URL=… REDIS_URL=… node apps/worker/src/all-in-one.ts`.
Reset local data: `DEMO_RESET_CONFIRM=reset-demo-data npm run demo:reset`.
Deploy: follow DEPLOYMENT.md "First-time setup" once; after that every green push to main deploys.

## How to test
`npm test` (257). New: all-in-one process test (1 and 2 API processes), demo reset (refuses without phrase; wipes visitors), PORT fallback, commit on `/live`.
Deploy scripts checked locally: `wait-for-deploy.ts` and all 5 smoke checks ok; `vercel build` produced the expected routes.

## 10 interview questions
1. **Why does the worker run inside the API container?** Render's free plan has
   no background workers. Demo job volume is tiny, so one container is fine;
   with real users I'd run `main.ts` as a separate service from the same image.
2. **How do you make sure there's exactly one worker with several API processes?**
   Only the cluster primary starts it; forks re-run the entry file but `cluster.isPrimary` is false there. A test runs 2 API processes and counts "worker started" = 1.
3. **What happens on SIGTERM?** The API stops accepting connections, finishes
   in-flight requests, runs shutdown hooks (the worker's `close()` waits for its
   current job), closes DB and Redis, exits 0, all within 25 s (Render waits 30 s).
4. **Why the Neon direct connection and not the pooler?** The pooler is PgBouncer
   in transaction mode: consecutive statements can hit different server
   connections, so session settings and session advisory locks break. We only need ~8 connections.
5. **How did Upstash's quota change your design?** I measured an idle BullMQ worker:
   ~9 commands/s, i.e. the monthly free quota in under a day. Longer drain
   delay, stalled interval and sweep brought it to ~1.2/s; the rest is BullMQ's 10 s cap when a delayed job is waiting.
6. **Why proxy /api through Vercel instead of calling Render directly?** Same
   origin: the HttpOnly session cookie stays first-party with SameSite=Lax,
   and there's no CORS configuration to get wrong.
7. **Walk through your deploy pipeline.** Lint/types/tests/e2e/docker → migrate →
   deploy hook → poll `/live` for the commit → Vercel prebuilt deploy → smoke test. Auto-deploys are off on both platforms.
8. **Why run migrations before deploying code, and what constraint does that create?**
   New code may need new columns; but the old code runs on the new schema
   during the switch, so migrations must be additive (expand now, contract in a later release).
9. **How do you roll back?** Render "Rollback" to the previous deploy, Vercel
   "Promote" the previous deployment, `git revert` on main. The database isn't
   rolled back; additive migrations keep old code working.
10. **How do you keep the public demo safe?** Fake `@example.com` data, banner on
    every page, nightly reset that deletes everything visitors typed, no request-body logging, secrets only in Render/GitHub, rate limits on, `RATE_LIMITS=off` and seeding refused in production.

## 5 teach-back questions (answer in your own words)
1. Using the clinic analogy, explain what the Vercel rewrite does and why the cookie keeps working.
2. Why can't the in-process worker just add its own SIGTERM handler?
3. A teammate renames a column in one migration. What breaks during the next deploy, and how should it be done instead?
4. The Upstash dashboard shows 450K commands used by the 20th. What are your options, cheapest first?
5. Why does the deploy job wait for the commit on `/live` instead of just waiting 3 minutes?
