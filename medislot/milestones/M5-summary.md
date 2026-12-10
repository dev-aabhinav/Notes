# M5: Caching and rate limiting

**Code:** dev-aabhinav/medislot `bd14cab` · **Tests:** 214 passing (27 files)

## What we built and why
- **Redis cache** for the availability calendar (the most-read endpoint), with
  invalidation on every way a slot can change: hold, confirm, release, cancel,
  reschedule, waitlist, schedule/leave edits, and the background jobs.
- **Rate limits**: login per IP and per email, signup per IP, booking writes per patient.
- **Measurement**: `X-Cache` header, hit/miss counters, admin stats endpoint,
  and a before/after benchmark.

*Clinic analogy:* the whiteboard of free chairs by the entrance (wiped whenever
the register changes), and a guard at the door who stops anyone asking 20 times a minute.

## Key decisions (ADR 0018)
1. **Cache reads, never decisions.** Holding a slot always checks Postgres, so a
   stale cache can cause a 409, never a double booking.
2. **Cache-aside with TTL 30 s + versioned keys.** INCR a per-doctor version to
   wipe all their dates in one command and to defeat the cache-aside race.
3. **Fail open** for both cache and limiter when Redis is down.
4. **Sliding-window log in Lua**: exact and atomic.
5. **Trust exactly N proxies** for client IP (`TRUST_PROXY_HOPS`).

## Benchmark (measured 2026-12-10, `bench/results/2026-12-10-availability-cache.md`)
Real HTTP to the real API (child process), 32 closed-loop clients, 56 keys,
15 s runs × 3 rounds, medians. Same 4-vCPU machine for everything; load-test traffic.

| Scenario | Cache | Throughput | p50 | p95 | p99 | Hit rate |
|---|---|---|---|---|---|---|
| read-only | off | 1,414 req/s | 21.67 ms | 32.52 ms | 38.58 ms | – |
| read-only | on | 4,262 req/s | 6.82 ms | 12.33 ms | 16.53 ms | 99.87% |
| 20 writes/s | off | 1,451 req/s | 21.37 ms | 30.58 ms | 36.22 ms | – |
| 20 writes/s | on | 3,781 req/s | 7.49 ms | 16.14 ms | 22.42 ms | 94.86% |

Zero errors in all 12 runs. Not a production number (no network hop, shared CPUs).

## Trade-offs
- Whole-doctor invalidation costs extra misses (94.9% vs 99.9%), buys simplicity and race-safety.
- Up to 30 s of staleness for changes nothing invalidates (holds expiring by time).
- Fail open = no brute-force protection during a Redis outage.
- Sliding log uses memory per request (fine at these limits).
- Cache stats are per API process.

## How to run
```bash
docker compose up -d --wait && npm run db:migrate && npm run db:seed
npm run dev:api
curl -i "localhost:4000/api/doctors/<id>/availability?date=<YYYY-MM-DD>"   # X-Cache: MISS, then HIT
npm run bench:availability -- --seconds 15 --rounds 3 --concurrency 32 --writes 20
```

## How to test
`npm test`. Just M5: `npx vitest run apps/api/test/cache.test.ts apps/api/test/rate-limit.test.ts`.

## 10 interview questions
1. **What do you cache and why there?** Availability per (doctor, date): most
   read, heaviest query, tolerates seconds of staleness because booking re-checks the DB.
2. **How can a cache never cause a double booking?** It only feeds the display;
   the hold goes to Postgres with constraints. Stale → 409, not a duplicate.
3. **How do you invalidate?** INCR a per-doctor version embedded in the key on
   every slot change (API and jobs); global version for nightly generation.
4. **Explain the cache-aside race and your fix.** Slow reader loads old data,
   writer commits + invalidates, reader writes old data back. With versions the
   reader writes under the old version nobody reads.
5. **Why a TTL if you invalidate?** Safety net for missed invalidations and
   time-based changes (expired holds, past slots); bounds staleness at 30 s.
6. **What happens when Redis goes down?** Cache and limiter fail open: reads go
   to Postgres (slower), limits are skipped; both logged. Bookings unaffected.
7. **What were the measured gains?** 3.0× throughput, p50 21.7 → 6.8 ms
   read-only; 2.6× and 94.9% hit rate with 20 writes/s. Same machine, so not a production claim.
8. **Which rate-limit algorithm and why?** Sliding window log in a Lua script:
   exact last-N-seconds count, atomic; fixed window allows 2× bursts at boundaries.
9. **Why limit login per IP and per email?** Different attacks: one IP trying
   many accounts vs a botnet guessing one account.
10. **How do you get the real client IP behind a load balancer?** `trust proxy`
    with exactly the known hop count; trusting all would let clients spoof X-Forwarded-For.

## 5 teach-back questions (answer in your own words)
1. Why is it safe for the calendar to show slightly old data, but not for the hold?
2. Walk through what happens to the cache when a patient cancels.
3. Explain why bumping a version is safer than deleting the key.
4. Why does the rate limiter need to be a single Lua script?
5. What does "fail open" mean for MediSlot, and when would you choose "fail closed"?
