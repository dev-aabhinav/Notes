# `apps/api/src/cache/availability-cache.ts`

## Purpose
A Redis cache for "which slots does Dr X have on date D?", the calendar
endpoint every patient hits while browsing.

*Clinic analogy:* the **whiteboard** by the entrance listing free chairs.
Reading it is faster than opening the register. When the register changes
for a doctor, the receptionist wipes that doctor's part of the board.

## The rule that makes caching safe here
The whiteboard is **only for looking**. A hold always goes to Postgres, where
the constraints decide. Worst case for a stale cache: a slot looks free and
the hold gets 409, or a free slot is hidden for up to 30 s. **Never a double booking.**
Interview line: "I cache reads, never decisions."

## Cache-aside (lazy loading)
`getOrLoad(doctorId, date, load)`:
1. `MGET` the global and doctor **versions** (one round trip; missing = 0).
2. Build key `avail:v1:<global>:<doctor>:<doctorId>:<date>`, `GET` it.
3. Hit → parse and return (`hits++`).
4. Miss → `load()` (the Postgres query), `SET key value EX ttl`, return (`misses++`).
`v1` in the key = format version: if the JSON shape changes, bump it and old
entries are simply ignored.

## Invalidation by version (the clever part)
`invalidateDoctors(ids)` = `INCR avail:ver:doctor:<id>` (in a MULTI). Every
key of that doctor now has a different name, so all their dates are wiped in
O(1); old keys die by TTL. Why not `DEL`?
1. A schedule change touches 14+ dates; we'd have to list them all.
2. **The cache-aside race:** reader reads DB (old) → writer commits + DEL →
   reader SETs its old data → stale for a full TTL. With versions, the reader
   read version 7 *before* its query; the writer made it 8; the reader writes
   under 7, which nobody reads. Tested in `cache.test.ts` ("the cache-aside race").

`invalidateSlots(db, slotIds)`: most code knows slots, not doctors; one
`SELECT DISTINCT doctor_id … = ANY($1::uuid[])` then invalidate.
`invalidateAll()`: `INCR avail:ver:all` (nightly slot generation, all doctors).
Version keys get a 7-day TTL so deleted doctors don't leave keys forever.

## Failure handling: fail open
Every Redis call is wrapped in `withTimeout(…, 200 ms)`. Redis slow/down →
log, `errors++`, read Postgres. A failed invalidation is bounded by the TTL.

## Why TTL 30 s even with invalidation?
Safety net for anything we forgot to invalidate, and slots passing into the
past / holds expiring drop out within 30 s. Tunable: `AVAILABILITY_CACHE_TTL`.

## Stats
In-memory counters per process (free per request): hits, misses, errors,
invalidations, hitRate. `GET /api/admin/cache-stats`. With 3 API servers each
reports its own.

## `createNoCache()`
Same interface, always loads. Used by most tests (they edit rows with SQL) and
for `AVAILABILITY_CACHE=off` (kill switch, and the benchmark's "before").

## What would break
- Remove an invalidation call (e.g. on cancel): the freed slot looks taken
  for up to 30 s. Not unsafe, but patients miss slots.
- Use `DEL` instead of versions: the race above can serve stale data.
- No timeout: a hung Redis would hang every calendar request.

## Measured
Same machine, 32 clients: read-only 1,414 → 4,262 req/s, p50 21.7 → 6.8 ms,
hit rate 99.9%; with 20 writes/s 3,781 req/s, 94.9% hit rate.
