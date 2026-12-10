# M0 summary: repository setup and architecture decisions

## 1. What was built and why
- **Repos:** created `dev-aabhinav/medislot` (private for now; flip to public in
  GitHub settings when ready). Notes live here in `Notes/medislot/`. Git identity
  set to Abhinav Tiwari in both.
- **Monorepo (npm workspaces):** `apps/api`, `apps/worker`, `apps/web`,
  `packages/shared`. One install, one lock file, one CI.
- **API:** Express 5 app with validated env config, Postgres pool (forced to
  UTC), Redis client, `GET /api/health/live` and `GET /api/health/ready`
  (parallel checks, 1 s timeout, 503 when degraded), JSON 404 + error handler,
  graceful shutdown.
- **Worker:** BullMQ worker on a `system` queue with a `ping` job, failure
  logging, graceful shutdown.
- **Web:** Vite + React + Tailwind page with the "Demo only" banner and a live
  API status line, Vite proxy for `/api`.
- **Shared:** Zod readiness schema used by API (type) and web (runtime check).
- **Infra & tooling:** Docker Compose (Postgres 16, Redis 7), `.env.example`,
  ESLint, Prettier, TypeScript (check-only), Vitest, MIT license, one Dockerfile
  for API + worker, GitHub Actions CI.
- **Docs:** 11 ADRs, first ARCHITECTURE.md, README with honest status.

```mermaid
flowchart LR
    Dev["npm run dev:*"] --> API & W[Worker] & Web
    API -- SELECT 1 --> PG[(Postgres)]
    API -- PING --> R[(Redis)]
    W -- BullMQ --> R
    Web -- "/api via Vite proxy" --> API
    CI["GitHub Actions"] -- "lint · format · typecheck · test · build · docker" --> OK((green))
```

## 2. Verified results (run during M0)
| Check | Result |
|---|---|
| `npm run lint` / `format:check` / `typecheck` | pass |
| `npm test` (local, real Postgres + Redis) | 6 files, 23 tests pass |
| Web production build | pass |
| Manual run: `/api/health/ready` | 200 `{"status":"ok",…}`; SIGTERM → "Shutdown complete" |
| Docker image | builds; container serves `/ready` 200; runs as user `node` |
| GitHub Actions, commit `bd0876d` | success (both jobs) |

Performance numbers: **Not measured yet** (none are relevant in M0).

## 3. Key decisions and trade-offs (details in `docs/adr/`)
| Decision | Trade-off accepted |
|---|---|
| Run TS directly on Node 22, no build | Needs Node ≥ 22.18; no enums; CI must type-check |
| Express 5 | Not the fastest framework; DB will be the bottleneck anyway |
| PostgreSQL enforces no-double-booking | Business rules partly live in SQL |
| Kysely + SQL migrations (M1) | More SQL to write than with Prisma, but every lock is visible |
| BullMQ + separate worker | One more process to deploy (decided with cost in M4) |
| Sessions over JWT (M1) | Session store in Redis; needs same-origin setup |
| Real Postgres/Redis in tests | Tests need Docker locally |
| npm workspaces, not Turborepo | No build caching; fine at this size |
| Free-tier hosting (M8) | Cold starts, command limits; measured in M8 |

Known gap: an invalid JSON request body currently returns 500 instead of 400.
No route accepts a body yet; fixed in M1 with the first POST route.

## 4. How to run
```bash
cp .env.example .env && npm install
docker compose up -d --wait
npm run dev:api      # :4000
npm run dev:worker
npm run dev:web      # :5173
```

## 5. How to run tests
`npm test` (Postgres + Redis must be up). Also `npm run lint`, `npm run typecheck`.

## 6. Ten interview questions with model answers
1. **Why does `/api/health` have two endpoints?**
   `/live` answers "is the process alive?" and touches nothing; if it fails the
   platform restarts the API. `/ready` checks Postgres and Redis; if it fails the
   platform stops routing traffic but doesn't restart, because restarting the
   API can't fix a database outage. Mixing them causes restart loops during a DB blip.
2. **Why split `app.ts` and `server.ts`?**
   `createApp` builds the app from injected dependencies without opening a port,
   so Supertest can test routes in memory with fakes (e.g. a DB that hangs).
   `server.ts` is the only place that reads env, opens connections and listens.
3. **How do you run TypeScript in production without compiling?**
   Node 22.18+ strips type annotations natively. `tsc` runs only as a checker in
   CI. `erasableSyntaxOnly` bans enums/namespaces, which would need real
   compilation. Trade-off: newer Node feature, and type errors don't block
   running, so CI must enforce them.
4. **What happens on SIGTERM?**
   Stop accepting connections (`server.close`), let in-flight requests finish,
   then close the pool and Redis, then exit 0. A 10 s unref'd timer force-exits if
   something hangs. Without it, deploys would cut bookings off mid-transaction.
5. **Why validate environment variables with Zod?**
   Env vars are untyped strings. Validating once at startup fails fast with all
   problems listed, gives typed config, and stops a typo from becoming a
   runtime `undefined` hours later.
6. **Why does the worker run as a separate process?**
   Isolation and independent scaling: slow emails or a burst of reminders can't
   delay booking requests, and a crashing job doesn't take the API down. Same
   image, different start command.
7. **Why `maxRetriesPerRequest: 1` in the API but `null` in the worker?**
   The API should fail fast so requests don't hang when Redis is down. Workers
   use long blocking commands to wait for jobs; a retry limit would kill them,
   so BullMQ requires `null`.
8. **Why store times in UTC and force it per connection?**
   One unambiguous timeline for comparisons and overlap checks; conversion to
   Asia/Kolkata happens only for display. Forcing `timezone=UTC` per connection
   means a managed DB in another region can't silently shift times.
9. **Why test against real Postgres and Redis instead of mocks?**
   The project's core claim is about locks and constraints under concurrency;
   mocks can't prove a lock works. Unit tests still use fakes for speed; CI uses
   service containers.
10. **Why one Docker image for API and worker?**
    They share code and dependencies; one image means they can't drift out of
    sync and there's one thing to build and scan. The platform picks the start command.

## 7. Five teach-back questions (answer these in chat)
1. In your own words, what is the difference between `/api/health/live` and
   `/api/health/ready`, and what should a hosting platform do when each one fails?
2. Walk through what happens, line by line, when the API receives SIGTERM while
   one request is still in progress.
3. Why does `withTimeout` call `clearTimeout` in a `finally` block, and does
   timing out cancel the database query?
4. The web app parses the `/ready` response with Zod even though the API is
   also TypeScript. Why is that not redundant?
5. Why does the Dockerfile copy the `package.json` files and run `npm ci`
   *before* copying the source code?
