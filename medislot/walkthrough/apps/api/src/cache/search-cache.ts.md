# `apps/api/src/cache/search-cache.ts` (M7)

## Purpose
Keeps `GET /api/doctors` answers in Redis for `SEARCH_CACHE_TTL` seconds (default 5).

*Clinic analogy:* the printed "our doctors and their next free time" leaflet,
reprinted every 5 seconds. Fine to hand out, because nobody books from the
leaflet: booking always goes to the register.

## Why (measured)
Mixed load (1,200 views/s + 30 bookings/s): Postgres at ~1.5 cores and writes
taking ~4 s. `pg_stat_statements` showed the doctor search (it computes each
doctor's next free slot) was **47% of all database time**. With the cache:
hold p95 3.89 s → 56.5 ms (with 2 processes), Postgres CPU 155 → 58.

## How it works
- `createSearchCache(redis, { ttlSeconds })` → `{ getOrLoad(query, load) }`.
- **Key:** `search:v1:` + sha1 of the query's non-empty entries **sorted by name**,
  so `?city=Pune&specialty=x` and `?specialty=x&city=Pune` share one entry.
  Hashing keeps keys short whatever the filters.
- Hit → parse and return `{ value, hit: true }`. Miss → `load()`, `SET … EX ttl`.
  The route sets `X-Cache: HIT|MISS` (handy in tests and k6).
- **Fail open:** every Redis call wrapped in a 200 ms timeout; on error just run
  the query. Redis down = slower, never broken.
- `createNoSearchCache()` when TTL is 0 (and in most tests).

## Why TTL only, no invalidation
Under load slots change many times a second; wiping on each change would mean
almost no hits. The search only *shows* "next free"; holding re-checks
Postgres, so the worst case is "shown free, hold gets 409" — never a double booking.
Contrast: the availability cache (M5) does invalidate, because a patient looks at that grid right before booking.
