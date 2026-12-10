# M3: Booking core & concurrency control

**Code:** dev-aabhinav/medislot `fde63a4` (CI green) · **Tests:** 147 passing (17 files)

## What we built and why
The heart of MediSlot: a patient can **hold** a slot for 5 minutes, **confirm**
it, **release** it, **cancel**, and **reschedule** atomically, and two patients
can never end up with the same slot, even when hundreds click at once.

*Clinic analogy:* the hold is a pencilled sticky note on the register line with
a 5-minute timer; confirming copies it into the register in pen; cancelling
strikes the line; rescheduling writes the new line and strikes the old in one
move. The four strategies are four ways the receptionists can avoid writing
two names on one line.

| Strategy | Idea | Analogy |
|---|---|---|
| Pessimistic | `SELECT … FOR UPDATE`, then check | hand over the line while writing |
| Optimistic (default) | `UPDATE … WHERE version = read` | "accept only if still rev 7" |
| Constraint | insert; unique index rejects the second | one box per slot; first pen wins |
| Serializable | SERIALIZABLE + retry on 40001 | work on photocopies; conflicting copies torn up |

All four sit behind one `claimSlot` interface (Strategy pattern), chosen by
`BOOKING_STRATEGY`. The database constraints from M1 stay underneath all of them
as the final safety net.

## Key decisions
- **Hold expiry lives in Postgres** (`expires_at > now()`), not a timer or job.
  An expired hold is ignored the instant it expires; no cleanup race.
- **DB clock everywhere** (`now()`), so multiple API servers agree.
- **Idempotency keys** on every state-changing booking call, stored with the
  saved response; the `(user, key)` primary key settles duplicate in-flight requests.
- **Lock both slots in id order** for reschedule → no deadlocks.
- **Default strategy: optimistic** (ADR 0015). Fastest in the storm together
  with serializable, but simpler and with no retries.

## The bug story (tell this in interviews)
The first pessimistic version locked the row and checked "active hold?" in one
`SELECT … FOR UPDATE`. Under READ COMMITTED, when a waiter gets the lock,
Postgres re-reads the locked row but the `EXISTS` subquery still uses the old
snapshot. Waiters saw "no hold" and tried to insert one. The partial unique
index rejected them (so no double booking), but the 30-concurrent test failed.
Fix: lock in one statement, read in a new one. Same fix applied to reschedule.
Lesson: tests with real concurrency + constraints underneath = defence in depth.

## Benchmark (measured 2026-12-10, `bench/results/2026-12-10-booking-strategies.md`)
DB-level storm: N load-test requests for one slot. Pool 20; 4 vCPU Xeon 2.30 GHz,
15 GiB; Node 22, Postgres 16.16 in Docker on the same machine; median of 5 rounds.

| Strategy | Wall N=100 | Wall N=500 | Throughput N=500 |
|---|---|---|---|
| Pessimistic | 99.1 ms | 423.6 ms | ~1,180 req/s |
| Optimistic | 23.8 ms | 76.1 ms | ~6,573 req/s |
| Constraint | 33.4 ms | 142.4 ms | ~3,511 req/s |
| Serializable | 27.0 ms | 78.0 ms | ~6,410 req/s (19 retries/storm) |

All 40 storms: exactly 1 winner, 0 errors, 0 double bookings (checked in the DB).
Limits: no HTTP layer, worst-case single-slot contention, same machine. HTTP-level numbers come in M7.

## Trade-offs
- Pessimistic serialises everyone and ties up pool connections while waiting.
- Constraint uses errors as control flow and can't say why it lost.
- Serializable needs retries everywhere and may abort unrelated work.
- Optimistic is great for the "one winner, everyone else just loses" case; in
  high-contention updates that *must* eventually succeed it would need retries.
- Idempotency keys are kept forever for now (cleanup job in M4).

## How to run
```bash
docker compose up -d && npm run db:migrate && npm run db:seed
npm run dev:api
npm run bench:booking -- --requests 100,500 --rounds 5 --pool 20
```

## How to test
`npm test` (147 tests). Concurrency: `npx vitest run apps/api/test/strategies.test.ts`.

## 10 interview questions
1. **How do you stop two patients booking the same slot?** Four layers: a hold
   claimed by one of four strategies; partial unique indexes on active holds and
   booked appointments; transactions; idempotency keys for retries. The
   constraints guarantee it even if app logic has a bug, which actually happened.
2. **Optimistic vs pessimistic locking?** Pessimistic locks before reading
   (others wait). Optimistic reads freely and writes only if the version is
   unchanged; losers get 0 rows. Optimistic suits rare conflicts or
   "loser just fails"; pessimistic suits must-succeed updates on hot rows.
3. **Why did your pessimistic version fail?** READ COMMITTED snapshot per statement;
   the locked row was re-read but the subquery wasn't. Separate lock and read statements.
4. **What does SERIALIZABLE give you and cost you?** Same result as some serial order,
   via SSI; costs 40001 aborts, retry logic, and wasted work under contention.
5. **How do holds expire?** `expires_at` compared to `now()` in every query; no job
   needed for correctness. A later job only tidies rows.
6. **What is an idempotency key and how is it implemented?** Client-sent id; first
   request inserts `(user, key, hash)`; duplicates get 409 in-progress or the saved
   response; different body → 422; 5xx deletes the key so a retry runs again.
7. **How do you avoid deadlocks in reschedule?** Lock both slots in a fixed order (by id);
   tested with two patients swapping slots at the same time.
8. **How did you benchmark, and what did you find?** Separate DB, warm-up, interleaved
   rounds, medians, correctness from the DB; optimistic ≈ serializable ≈ 6.5k req/s at
   N=500, constraint ~3.5k, pessimistic ~1.2k; all correct.
9. **Why optimistic as default if serializable is as fast?** Same speed, no retries,
   easier to reason about, doesn't risk aborting unrelated transactions.
10. **What would change with multiple API servers?** Nothing for correctness: all
   arbitration is in Postgres with its clock. Pool sizes must fit Postgres's connection limit.

## 5 teach-back questions (answer in your own words)
1. Explain the sticky-note hold and why it expires by itself without a cleanup job.
2. Walk through what happens when 3 patients run the optimistic UPDATE at the same moment.
3. Why did locking and checking in one statement let waiters see stale data?
4. Why does the idempotency middleware save the response *before* sending it?
5. Why does reschedule lock the two slots in id order?
