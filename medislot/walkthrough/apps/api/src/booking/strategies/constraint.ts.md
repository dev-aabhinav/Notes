# `apps/api/src/booking/strategies/constraint.ts`

**Strategy 3: let the unique constraint decide.**

*Clinic analogy: the register has exactly one box per slot. Whoever writes in
the box first wins; the next person finds it filled.*

## Steps (one transaction)
1. Release expired holds for the slot.
2. `INSERT INTO slot_holds … SELECT … FROM slots WHERE id = $1 AND future AND
   status IN ('available','held') AND NOT EXISTS (booked appointment)`.
   - 0 rows inserted → slot past/booked → `unavailable` (or `not_found`).
3. Mark slot held → `ok`.
4. If another transaction inserted first: our INSERT **waits** for it (Postgres
   must know whether that row will commit), then fails with **23505** →
   caught → `conflict`.

## Trade-offs
- Least logic: the database index *is* the lock.
- Every loser does real work (insert, wait, error, rollback), so it's slower
  than optimistic in a storm (N = 500: 142.4 ms vs 76.1 ms).
- It never "looks first", so a second patient gets `conflict` even when
  calmly trying an already-held slot (test accepts that). Can't tell *why* it lost.
- Errors as control flow: logs and monitoring see many 23505s.
