# M7: Load testing with k6, two bottlenecks found and fixed

**Code:** dev-aabhinav/medislot `fb925da` · **Tests:** 252 Vitest tests + 12 Playwright ·
**Record:** `bench/results/2026-12-10-k6-load-tests.md` (raw outputs in `bench/results/2026-12-10-k6/`)

All numbers: load-test traffic on one 4-vCPU cloud container, k6 + API +
Postgres + Redis on the same machine. Not a production claim.

## What we built and why
- **k6 scripts** (`bench/k6`): booking storm on one slot, browsing at a fixed
  arrival rate, mixed browsing + booking. They go through the real HTTP API (login, sessions, idempotency).
- **Load-test users** (`npm run loadtest:users`), a separate `medislot_load` database, `RATE_LIMITS=off` for local runs only (refused in production).
- **Fix 1: cluster mode** (`cluster.ts`, `WEB_CONCURRENCY`), with the Lab lock moved to a Postgres advisory lock.
- **Fix 2: 5-second search cache** (`search-cache.ts`, `SEARCH_CACHE_TTL`).
- Small: per-request Zod schemas hoisted; `DB_POOL_MAX` setting.

*Clinic analogy:* M7 is the fire drill. We sent hundreds of stand-in actors at
the desk, timed every step, found the first queue (one receptionist), opened
more desks, then found the next queue (clerks busy reprinting the doctor list)
and printed a leaflet every 5 seconds instead.

## What we measured
**Storms (12 runs: 100 and 500 patients on one slot, all 4 strategies, then 500 again with 2 processes):** exactly 1
winner every time, 0 unexpected responses, 0 slots taken twice in the database.
500-patient hold med/p95: pessimistic 1.49 s / 1.54 s (they queue), optimistic
603 / 891 ms, constraint 733 / 892 ms, serializable 729 / 811 ms. Two processes didn't make storms faster.

**Browsing, doctor search med / p95:** before: 4.7 / 296 ms at 1,500 req/s;
at 2,000 req/s 1.16 s / 1.87 s (only 1,784 achieved). 2 processes at 2,000:
14.3 / 415 ms. After (2 processes + cache): 2,000 → 1.8 / 13.4 ms; 3,000 → 4.5 / 41.1 ms.
At 4,000 k6 itself used ~1 core, so that run measures the box, not just the API.

**Mixed (1,200 views/s + 30 bookings/s, 60 s):** hold p95 3.89 s → 56.5 ms,
confirm p95 4.63 s → 63.3 ms, Postgres CPU 143 → 58 (100 = one core), 0 double bookings in every run.

## The two bottlenecks (in order)
1. **One API process = one core.** Evidence: process at ~95% of one core,
   queries waiting 0.6–0.8 s for a pooled connection, pool 30 made it worse,
   CPU profile with no single hot spot, 2 processes removed most of it.
2. **Postgres CPU, half of it the doctor search.** `pg_stat_statements`: 30,830 search calls, 47% of DB time in 60 s. 2 processes ≈ 1 process here.

## Key decisions (ADR 0020)
1. **Measure first, fix the first real bottleneck** (the pool looked guilty; it wasn't).
2. **node:cluster** in one container (free hosting has one container), default 1 process.
3. **Global state can't live in one process:** Lab lock → Postgres advisory lock.
4. **TTL-only search cache, no invalidation**: search only shows; holding re-checks Postgres.
5. **Arrival-rate load model**: a closed (VU) model slows down with the server and hides the problem.

## Trade-offs
- Search can be up to 5 s stale → "shown free, hold gets 409" at worst.
- N processes = N pools: N × `DB_POOL_MAX` must fit the database's connection limit; N × memory.
- Same-machine tests: k6 steals CPU from the API at high rates; numbers are relative, for this box.
- k6 not in CI (minutes long, needs a quiet machine); unit/integration tests cover the code.
- Not measured yet: the deployed site (M8), several machines, real network latency.

## How to run
See `bench/k6/README.md`: create `medislot_load`, migrate, seed,
`npm run loadtest:users -- 500`, start the API with `RATE_LIMITS=off
REDIS_URL=redis://localhost:6379/2 WEB_CONCURRENCY=2 node apps/api/src/cluster.ts`,
then `npm run k6 -- /k6/booking-storm.js -e STORM=500` (or browsing/mixed) and the verify SQL.

## How to test
`npm test` (252), new: env RATE_LIMITS switch, Lab advisory lock across "processes", 4 search-cache tests. k6 storms fail on `holds_won != 1`.

## 10 interview questions
1. **How did you find the first bottleneck?** Ramped browsing with k6 until latency
   climbed (~1,500–2,000 req/s), then looked at evidence: API process at one full
   core, queries waiting for pool connections, a CPU profile. Bigger pool made it worse, so the pool was a symptom; CPU in one process was the cause.
2. **Why did a bigger connection pool make it slower?** The process was CPU-bound.
   More connections let more requests be in flight at once, each competing for the same core and the event loop, so each one took longer.
3. **Why node:cluster and not worker threads?** Our work is many independent
   HTTP requests; cluster runs whole copies of the server with no code change.
   Worker threads suit splitting one heavy computation.
4. **What breaks when you run several processes?** Anything kept in process
   memory: the Lab's one-run-per-slot `Set`. Moved to a Postgres advisory lock.
   Sessions, rate limits, caches and queues were already in Redis/Postgres.
5. **How does the advisory lock work?** `pg_try_advisory_lock(hash of 'lab:'+slotId)`
   on one borrowed connection; false → 409 at once. Unlock on the same connection in `finally`; if the process dies the connection closes and Postgres releases it.
6. **Why cache search without invalidation?** Slots change many times a second
   under load; invalidating would kill the hit rate. Search only displays; the
   hold re-checks Postgres with constraints, so staleness costs at most a 409.
7. **Why arrival rate and not a fixed number of VUs?** A closed model waits for
   each response before sending the next, so a slow server gets less traffic —
   hiding the problem. Real patients don't wait for other patients.
8. **Why is p95 reported, not average?** Averages hide the slow tail; p95 is what 1 in 20 patients feels.
9. **Did more processes make booking storms faster?** No. A storm on one slot is
   contention on one row; it's limited by Postgres locking, not API CPU. Correctness held: 1 winner, 0 double bookings.
10. **What can't these numbers tell you?** Production capacity: everything ran on
    one 4-vCPU box with no network; k6 itself used up to a core. They show relative before/after on the same machine.

## 5 teach-back questions (answer in your own words)
1. Using the clinic analogy, explain why adding clerks (connections) didn't help but adding desks (processes) did.
2. What would go wrong with the Concurrency Lab if we had kept the in-memory `Set` with 2 processes?
3. Why is it safe for the doctor list to be 5 seconds old, but the booking itself must always be fresh?
4. If the hosting plan allows 20 database connections and you run 3 API processes, what should `DB_POOL_MAX` be, and why?
5. Walk through how you'd find the *next* bottleneck after M7.
