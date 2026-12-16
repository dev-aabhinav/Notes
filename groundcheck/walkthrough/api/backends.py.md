# `api/backends.py`: Redis, Postgres, and their in-memory stand-ins

## What this file is for
**Analogy.** Four pieces of office furniture:
- the card index (the verdict cache);
- the door counter (the rate limit);
- the petty-cash ledger (daily spend);
- the filing cabinet (saved checks).

In production they live in shared rooms (Redis, Postgres) so every API worker uses the same ones. If a room is locked at start-up, each worker uses a notebook on its own desk instead, and `/ready` says so.

**Technical.** Each piece is a small `Protocol`:
- `Cache`, from `verifiers/cache.py`;
- `RateLimiter`;
- `SpendLedger`;
- `CheckStore`.

Each has a Redis or Postgres implementation and a memory implementation. `connect(settings)` returns a `Backends` with whatever is reachable, plus a `status` dict for `/ready` (ADR 0032).

```mermaid
flowchart LR
    C["connect(settings)"] --> R{"Redis ping ok?"}
    R -- yes --> R1["RedisCache, RedisRateLimiter,<br/>RedisSpendLedger"]
    R -- no --> R2["MemoryCache, MemoryRateLimiter,<br/>MemorySpendLedger"]
    C --> P{"Postgres connect ok?"}
    P -- yes --> P1["PostgresCheckStore<br/>(create table, delete > 30 days)"]
    P -- no --> P2["MemoryCheckStore (newest 1,000)"]
```

## Why Redis for some things and Postgres for others
- **Redis** (in-memory key-value): counters and short-lived values, with built-in expiry and atomic `INCR`. That fits a cache, rate-limit counters and a daily total.
- **Postgres**: durable records you look up by id and may query later (by date, by groundedness). That fits saved checks.

## Rate limiting: fixed window
- `_window(now, 60)` → (window index = `now // 60`, seconds left in the window).
- **Redis version**: `INCR rl:<ip>:<index>`, then `EXPIRE` it. Both are sent in one *pipeline* (one network round trip). `INCR` is atomic, so two workers can never both read 4 and write 5.
- **Weakness, stated in the code**: a client can send `limit` requests at 0:59 and `limit` more at 1:00, which is 2× the limit in 2 seconds. A sliding window or token bucket fixes that at more cost. For abuse protection on a demo, fixed is enough.
- **Memory version**: same arithmetic in a dict, and old windows are deleted on each hit so the dict cannot grow forever.

## Daily spend
- One key per UTC day (`spend:2026-12-16`), so budgets reset at 00:00 UTC.
- `INCRBYFLOAT` is atomic across workers. The key expires after 3 days (kept for the runbook, then forgotten).
- `add` ignores amounts ≤ 0, so free checks make no writes.

## Saved checks (Postgres)
- **Table `checks`**: id, created_at, groundcheck_version, answer, groundedness, n_claims, plus `report JSONB`. A few real columns can be indexed and queried. The full report is stored as JSONB, so a change to the report shape needs no database migration.
- **`CREATE TABLE IF NOT EXISTS` at start-up** instead of a migration tool: enough for one table that has never changed. ADR 0032 says a migration tool (for example Alembic) comes in when the schema first needs to change.
- **ids**: `uuid4().hex` (122 random bits), so share links cannot be guessed or enumerated, unlike 1, 2, 3.
- **Retention**: on start-up, `DELETE ... WHERE created_at < now() - make_interval(days => 30)`. Pasted answers may be private, so we do not keep them forever. The index on `created_at` keeps that delete cheap.
- **Parameterised SQL** (`%s` placeholders) everywhere, so user text never becomes SQL (no SQL injection).
- **Connection pool** (`psycopg_pool`, 1–4 connections): opening a Postgres connection per request costs milliseconds and server memory, so a pool reuses a few.

## `connect`: failing fast
The first version waited for the pool's full timeout (about 5 s) when Postgres was down. Now a direct `psycopg.connect(connect_timeout=3)` runs first. When nothing is listening, it fails in milliseconds (the fallback test went from 5.4 s to 0.13 s). If the pool was created and a later step failed, `pool.close()` stops its background reconnect attempts.

## Interview line
"Every backend is a protocol with a Redis or Postgres implementation and an in-memory fallback. The API keeps answering when a dependency is down, and `/ready` tells you which one you got. Rate limiting fails open, money fails closed."

## Tests (`tests/test_backends.py`)
- The fixed window, with a fake clock.
- Spend resets each day.
- Store round trip and retention.
- `connect` falls back when nothing is listening.
- **Live test** against real Redis and Postgres, gated on `GROUNDCHECK_TEST_SERVICES=1`. CI runs it in a separate job with `redis:7` and `postgres:16` service containers. It also passed locally.
