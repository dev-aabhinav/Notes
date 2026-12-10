# `apps/api/src/lab/service.ts`

## Purpose
Runs the Concurrency Lab: N simultaneous hold attempts at **one real slot**
using the **same strategy functions** as the booking API, then proves in the
database that exactly one won, then cleans up.

*Clinic analogy:* N people rush the desk for the same chair; we count who got
it and then open the register to check only one name is written.

## Pieces
- `ensureLabPatients(db, n)`: load-test patients `loadtest.lab.N@example.com`,
  created once with `generate_series` + `ON CONFLICT DO NOTHING`. Their
  `password_hash` is `'x'`, not a valid scrypt hash, so **nobody can log in as them**.
- **One run per slot (M7: Postgres advisory lock).** Overlapping runs would ruin
  each other's numbers → 409 `LAB_BUSY`. M6 used an in-memory `Set`, which only
  works inside one process. With cluster mode (M7) there are several API
  processes, so `runLab` now borrows one connection (`db.connection().execute`)
  and calls `pg_try_advisory_lock(hashtextextended('lab:' || slotId, 0))`:
  - *try* = don't wait; false → `LAB_BUSY` straight away.
  - The lock is a number, so the slot id is hashed to a 64-bit key; `lab:` prefix keeps it apart from any other lock we might add.
  - Session-level lock: it belongs to that one connection, so we must unlock on
    the **same** connection (`finally` → `pg_advisory_unlock`). If the process
    dies, Postgres drops the connection and the lock with it: no stuck locks.
  - The storm itself uses other pool connections, which is why `labPoolSize` = `DB_POOL_MAX − 1`.
  - *Clinic analogy:* the "demo room in use" sign now hangs on the register itself, so every receptionist sees it, not a sticky note on one desk.
- `runLab`: checks the slot exists and is claimable (else 409 `SLOT_NOT_FREE`),
  then for each chosen strategy: `storm` → DB check → `cleanUp` → cache invalidate. `finally` cleans up even on error.
- `storm`:
  - `Promise.all(patients.map(...))` starts every claim before awaiting any: N at once.
  - Each claim times itself with `performance.now()`. The pool lets ~10 into
    Postgres at a time; waiting for a connection is part of the latency (honest).
  - Counts outcomes: success / unavailable ("saw it taken") / conflict ("lost the race at write time") / error.
  - Emits `progress` at most every 50 ms (not per request: 500 lines of JSON would flood the stream).
  - Computes wall time, throughput, p50/p95/p99/max (`percentile` on the sorted list).
- **DB check** after the storm: active holds + booked appointments on the slot;
  `doubleBookings = max(0, holds + booked − 1)`. The verdict comes from the
  database, not from the app's own counters.
- `cleanUp`: releases the lab's holds and `freeSlotIfUnused`, so the slot is bookable again.

## Why call strategies directly (not HTTP)?
To measure the **locking strategy**, not Express, idempotency or the rate
limiter (same approach as `bench:booking`). The API endpoint that triggers it is still protected (login, 10 runs/min).
