# `apps/api/src/booking/strategies/pessimistic.ts`

**Strategy 1: pessimistic locking (`SELECT … FOR UPDATE`).**

*Clinic analogy: the receptionist covers that line of the register with her
hand while writing. Others wait; when she lifts it, they see it's taken.*

"Pessimistic" = assume a conflict will happen, so lock before reading.

## Steps (one transaction)
1. `SELECT id FROM slots WHERE id = $1 FOR UPDATE`: take the row lock; wait
   here if another transaction has it. No row → `not_found`.
2. `readSlot` **in a new statement** → not claimable → `unavailable`.
3. Release expired holds, mark slot held, insert hold → `ok`.
4. COMMIT releases the lock; the next waiter proceeds and sees the hold.

## The bug we found (great interview story)
The first version did lock + check in **one** statement:
`SELECT …, EXISTS(active hold) … FROM slots WHERE id = $1 FOR UPDATE`.

In Postgres's default **READ COMMITTED** isolation, each statement reads a
**snapshot** taken when the statement starts. When `FOR UPDATE` has to wait,
Postgres re-reads *the locked row* after the other transaction commits
("EvalPlanQual"), but the `EXISTS` subquery keeps using the old snapshot. So
waiters saw the slot row as `held` (fresh) but "no active hold" (stale), passed
the check, and tried to insert a second hold.

The **partial unique index** `slot_holds_one_active_per_slot` rejected it
(23505), so no double booking happened, but the 30-way test failed. Fix: lock
in one statement, read in the next; the second statement gets a fresh snapshot
that includes the winner's commit. Defence in depth, proven by a real bug.

## Trade-offs
- Simple, obviously correct, no retries.
- In a storm, requests run **one at a time** through the lock; each waiting
  request holds a pool connection, which can starve unrelated requests.
  Benchmark: N = 500 median 423.6 ms vs 76.1 ms for optimistic.

## Tests
`strategies.test.ts` (6 cases × 4 strategies): 30 concurrent → 1 winner;
held → refused; expired hold taken over; booked → refused; unknown → not_found;
failure mid-way (FK error) → full rollback, slot untouched.
