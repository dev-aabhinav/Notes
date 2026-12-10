# `apps/api/src/booking/service.ts`

Everything after the contested claim: `confirmHold`, `releaseHold`,
`cancelAppointment`, `rescheduleAppointment`, `listMyAppointments`. These act
on **one patient's own** rows, so a plain row lock (`FOR UPDATE`) is enough.

| Step | Clinic analogy |
|---|---|
| confirm | copy the sticky note into the register in pen, peel off the note |
| cancel | strike through the line; the chair is free |
| reschedule | in one move: write the new line, strike the old |

## `confirmHold(holdId, patientId)`
1. `SELECT … FROM slot_holds WHERE id = $1 AND patient_id = me FOR UPDATE`.
   Another patient's hold id isn't found → 404 (can't steal holds by guessing).
   Locking the hold stops two confirms of the same hold racing.
2. Released → `409 HOLD_NOT_ACTIVE`; expired (`expires_at <= now()`) → **`410 Gone`**.
3. Insert appointment; release the hold; slot → `booked`, `version + 1`.
4. A 23505 from `appointments_one_booked_per_slot` → 409 (last line of defence).
Returns a DTO joined with doctor name and times.

## `releaseHold`
`UPDATE … SET released_at = now() WHERE id AND patient_id = me AND released_at IS NULL RETURNING slot_id`.
One statement both checks and acts (no check-then-act race). Slot back to `available`.

## `cancelAppointment`
Lock my appointment (`FOR UPDATE OF a`: lock only the appointments row, not
the joined slot). Must be `booked` and in the future. Set `cancelled` +
`cancelled_at` (the CHECK constraint requires both together); slot →
`available`. M4 will queue waitlist promotion here.

## `rescheduleAppointment` (atomic)
1. Lock my appointment; must be booked and upcoming; new slot ≠ old.
2. **Lock both slots ordered by id** (`ORDER BY id FOR UPDATE`). If A moves to
   B's slot while B moves to A's, both lock the lower id first, so one waits
   instead of each holding one lock and waiting for the other (**deadlock**).
   Tested: simultaneous swap → both 409, no 500, data intact.
3. Read slot state in a **new statement** (fresh snapshot after waiting; same
   lesson as pessimistic.ts).
4. Same doctor required (`DIFFERENT_DOCTOR` otherwise); target must be claimable.
5. Insert new appointment (`rescheduled_from_id = old`), cancel old, new slot
   `booked`, old slot `available`, all in one transaction. Others see all or nothing.
6. Any failure → rollback → patient keeps the original (tested).
7. 23505 → 409; 40P01 (deadlock, shouldn't happen) → `409 CONFLICT_RETRY`.

## Tests (`bookings.test.ts`)
Hold hides slot (5-min expiry); confirm; expired → 410 and another patient can
take it with no cleanup job; other's hold → 404; second confirm → 409; release
frees; doctors → 403; cancel frees and rebook works; double/foreign cancel;
reschedule moves and links; taken target keeps original; simultaneous swap;
different doctor → 400.

## M4 changes
- `confirmHoldInTransaction(trx, …)`: confirm's body extracted so
  `acceptOffer` can confirm inside its own transaction. It also flips a
  matching waitlist entry (`offered_hold_id = hold`) to `accepted`.
- `releaseHold` returns the slot id (route queues promotion) and marks a
  matching offer `cancelled` (releasing an offer's hold = declining it).
- `rescheduleAppointment` returns `{ appointment, freedSlotId }`.
