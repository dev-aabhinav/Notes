# `apps/api/src/booking/strategies/optimistic.ts` (the default)

**Strategy 2: optimistic locking with a version column.**

*Clinic analogy: you note the page's revision ("rev 7"), fill in your form,
and hand it in: "accept only if the page is still rev 7". If someone wrote on
it meanwhile (rev 8), your form is rejected.*

"Optimistic" = conflicts are rare, so don't lock while reading.

## Steps (one transaction)
1. `readSlot` (no lock) → not claimable → `unavailable`.
2. `UPDATE slots SET status='held', version = version + 1 WHERE id = $1 AND version = $read`.
3. `numAffectedRows === 0` → someone changed the slot since we read → `conflict`.
4. Release expired holds, insert hold → `ok`.

## Why step 2 is safe under concurrency
Two transactions run the UPDATE at once: the second **waits** on the row lock
the first UPDATE took. When the first commits, Postgres re-evaluates the
second's `WHERE version = 3` against the new row (version 4) → 0 rows. Exactly
one matches. No explicit lock is held while reading or while the app thinks.

## No retry
Losing means another patient now holds the slot; retrying would just read
"unavailable". (Contrast: optimistic locking on, say, a profile edit would
re-read and retry.)

## Safety net
If somehow two got through, the partial unique index on holds raises 23505 →
caught → `conflict`.

## Benchmark
N = 500 storm: median 76.1 ms, ~6,573 req/s; ~19 losers per storm hit the
version check (`conflict`), the rest saw the hold (`unavailable`). Chosen as
default (ADR 0015).
