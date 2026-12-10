# M5 tests

## `cache.test.ts` (11)
Builds an app with the **real** cache under a random prefix.
- miss then hit with identical body; unknown doctor never cached; TTL expiry (1 s).
- Invalidation: hold, release, cancel, reschedule, doctor schedule change,
  hold-expiry job; and only the affected doctor is wiped.
- The race: a slow reader gated mid-load, an invalidation lands, the reader
  finishes → the next read is a MISS with new data.
- Redis down (client to port 1, no retries) → value from "Postgres", no throw, errors counted.
- Admin cache-stats shows hits 2, misses 1, hitRate 2/3.

## `rate-limit.test.ts` (10)
App with tiny limits and a fresh limiter prefix per test.
- Login per email (case/space-insensitive) → 429 with Retry-After 1–60; other email fine.
- Login per IP across emails; fake X-Forwarded-For ignored unless trusted; trusted → separate buckets.
- Signup per IP; booking per patient (reads not limited, other patient unaffected).
- Limiter: atomic (20 → 5), sliding (allowed again after the window), fails open.
