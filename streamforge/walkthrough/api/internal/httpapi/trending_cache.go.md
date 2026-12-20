# `api/internal/httpapi/trending_cache.go`

## What this file is for (plain English first)
The "most popular this week" **board in the lobby**. Before M9, every
visitor who looked at it made the records office re-add a week of ticket
sales for every film: 11 ms of the office's time per look, two thirds of
all its work in the load test. But the board says the same thing to
everyone and the sales only reach the office every 10 s. So now the front
desk **writes the board once and leaves it up for 30 s**. When it gets
stale, the first visitor asks the office for a new one and **everyone else
waits a moment for that same answer** instead of all asking at once.

```mermaid
flowchart TD
  R[request] --> T{ttl <= 0?}
  T -- yes --> L0[load from Postgres]
  T -- no --> M[lock mutex]
  M --> F{cached and younger than ttl?}
  F -- yes --> C[return cached list]
  F -- no --> L[load from Postgres]
  L -- error --> E[return error, cache unchanged]
  L -- ok --> S[store list + time] --> C
```

## Concepts introduced here
- **TTL cache**: keep a value for a fixed time, then refresh.
- **Cache stampede**: when a popular cached value expires under load, many
  requests miss at once and all hit the database. Holding the mutex while
  loading makes them wait for one load.
- **Don't cache errors**: a failed refresh must not be served for 30 s.
- **Shared slice**: every request gets the same `[]store.Card`; callers
  must not modify it (`s.cards` builds a new slice for JSON).
- **Injectable clock** (`now func() time.Time`) so tests control time.
- **Per-process cache**: each API instance has its own copy (one query per
  instance per 30 s); no Redis hop.

## Block by block
- Long comment: the measured reason (ADR 0030) and the stampede choice.
- `trendingCache` struct: `ttl`, `now`, `mu`, `cards` (nil = nothing yet),
  `at`.
- `newTrendingCache(ttl)`: real clock.
- `get(ctx, load)`: no caching if `ttl <= 0`; else lock, serve if fresh,
  else load, store on success, return.

## Tests
`trending_cache_test.go`. `TestTrendingAndAnalytics` sets the TTL to 0
because it reads Trending before and after views.

## What would break if removed
`handleTrending` uses it; without the cache, the API's read capacity on the
load-test machine drops back from about 2,400 to about 1,000 requests/s.
