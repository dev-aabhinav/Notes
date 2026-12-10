# `apps/api/src/middleware/rate-limit.ts`

## Purpose
At most `limit` requests per `windowSeconds` per key (IP, email, patient).
*Clinic analogy:* the guard at the door: "you've asked 20 times this minute, wait."
Stops password guessing and slot-hoarding bots.

## Algorithm: sliding window log (Lua in Redis)
For key K, a **sorted set** of request timestamps:
1. `ZREMRANGEBYSCORE K 0 now-window`: drop entries older than the window.
2. `ZCARD K`: how many in the last window.
3. ≥ limit → refuse; `retryAfter = oldest + window - now`.
4. Else `ZADD K now member`, `PEXPIRE K window` (key disappears when idle).

**Why Lua?** Redis runs a script atomically: two simultaneous requests can't
both read 19 and both be let in. Same check-then-act race as double booking,
same cure: one indivisible step. Tested: 20 simultaneous, limit 5 → exactly 5.

**Why sliding, not fixed window?** Fixed "20 per calendar minute" allows 20 at
12:00:59 + 20 at 12:01:00. Sliding always counts the last 60 s.
Cost: one set entry per request; fine for small limits. Token bucket would be
O(1) memory; alternative noted in ADR 0018.

`member` = time + pid + counter, so two requests in the same millisecond are
two entries (a set ignores duplicates).

## Limits (`DEFAULT_RATE_LIMITS`)
login per IP 20/15 min, login per email 10/15 min, signup per IP 10/h,
booking writes per patient 30/min. `NO_RATE_LIMITS` for unrelated tests.

## `rateLimit(limiter, name, rule, keyOf)` middleware
`keyOf(req, res)` → key or null (skip). Sets `RateLimit-Limit`,
`RateLimit-Remaining`; on refusal 429 `RATE_LIMITED` + `Retry-After` seconds
(rounded up, never 0).

## Fail open
Redis down → allow + log. Trade-off: no brute-force protection during an
outage, but logins and bookings keep working. A bank would fail closed.

## Client IP and `trust proxy`
Behind a hosting load balancer, `req.ip` would be the balancer's IP (everyone
shares one bucket). `TRUST_PROXY_HOPS=1` tells Express to take the client from
`X-Forwarded-For`, trusting exactly one hop. Never "trust all": a client could
send a fake header and get a fresh bucket each time (tested).

## M6
New rule `labPerUser: { limit: 10, windowSeconds: 60 }` for `POST /api/lab/runs`
(its own budget, so the Lab never eats the booking limit and vice versa).

## M7 addition
`createNoRateLimiter()`: lets everything through, no Redis. Used only when `RATE_LIMITS=off` (refused in production), so k6 can send thousands of logins from one IP.

## M9 addition
`demoReset: { limit: 1, windowSeconds: 600 }`, used with the key `'all'`: a site-wide budget rather than per user or IP.
