# `apps/api/src/booking/strategies/serializable.ts`

**Strategy 4: SERIALIZABLE transactions with retries.**

*Clinic analogy: everyone works on their own photocopy of the register. When
you hand it back, the head receptionist checks whether the result could have
happened if people had gone one at a time. If not, your copy is torn up and
you start again.*

## Concepts
- **Isolation level**: how much concurrent transactions can see of each other.
  Postgres default is READ COMMITTED. **SERIALIZABLE** promises the result
  equals *some* one-at-a-time order.
- Postgres implements it with **SSI** (Serializable Snapshot Isolation): it
  tracks what each transaction read and wrote and aborts one with **40001**
  when a dangerous pattern appears.

## Steps
```
for attempt 1..5:
  BEGIN ISOLATION LEVEL SERIALIZABLE
    readSlot (plain read) → unavailable?   release expired; mark held; insert hold
  COMMIT
  on 40001 / 40P01 → wait (exponential backoff + jitter) and retry
  on 23505 → conflict
after 5 → conflict
```
The code inside looks *naive* (no lock, no version). The database supplies the safety.

## Backoff with jitter
Waits 5–10 ms, 10–20 ms, 20–40 ms… The random part stops all losers retrying
at the same instant and colliding again ("thundering herd").

## Trade-offs
- Easy to write correct code; Postgres does the hard part.
- Every caller must retry; aborted work grows with transaction size and
  contention; SSI can also abort transactions touching related rows.
- Benchmark N = 500: median 78.0 ms (tied with optimistic), 519 attempts for
  500 requests (19 retries per storm).
