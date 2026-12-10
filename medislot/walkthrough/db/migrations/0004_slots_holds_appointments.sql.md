# `db/migrations/0004_slots_holds_appointments.sql`

## Purpose
The heart of the project: `slots`, `slot_holds` and `appointments`, with the
constraints that make double booking impossible at the database level.

| Engineering | Clinic analogy |
|---|---|
| slot | a chair in the doctor's room at a given time |
| hold | sticky note with your name, valid 5 minutes |
| appointment | the entry in the register, in pen |

## Concepts
- **Partial unique index**: `CREATE UNIQUE INDEX … WHERE <condition>`. Uniqueness
  applies only to rows matching the condition. Exactly what "only one
  *active* X" needs.
- **Version column**: used for optimistic locking (M3).

## `slots`
- `status` (available / held / booked / blocked): what the M3 strategies update.
- `version integer DEFAULT 0`: optimistic locking reads the version, then
  `UPDATE … WHERE id = $1 AND version = $2`. If someone changed the row in
  between, 0 rows are updated and the loser knows it lost.
- `slots_no_overlap` (EXCLUDE): a doctor can't have overlapping slots even if
  slot generation runs twice or has a bug.
- `slots_doctor_starts_idx`: "next free slots for Dr X" (M2).

## `slot_holds`
- `expires_at` lives **in Postgres**. The M4 job only tidies up. If the job is
  late or Redis is down, code still treats a hold past `expires_at` as gone.
  Correctness never depends on Redis.
- `slot_holds_one_active_per_slot`: `UNIQUE (slot_id) WHERE released_at IS NULL`.
  Two patients can't both hold a slot. Note: the index can't say "and not
  expired" (index conditions can't use `now()`, which changes over time), so the
  M3 hold logic first releases an expired hold in the same transaction.

## `appointments`
- `doctor_id` is copied from the slot (**denormalised**) so "Dr X's
  appointments" needs no join. Trade-off: must stay in sync (it never changes for a slot).
- `rescheduled_from_id`: links a rescheduled booking to the one it replaced.
- `CHECK ((status = 'cancelled') = (cancelled_at IS NOT NULL))`: compares two
  booleans. Cancelled ⇔ has a cancel time. Prevents half-updated rows.
- **`appointments_one_booked_per_slot`**: `UNIQUE (slot_id) WHERE status = 'booked'`.
  **The last line of defence.** Whatever bug or race happens in the app, a
  second booked row for the same slot fails with `23505`. Cancelled rows don't
  count, so a slot can be rebooked after a cancellation.

## Tests (`schema.test.ts`)
- Second booked appointment for a slot → 23505.
- Cancel then rebook → allowed.
- **20 simultaneous INSERTs for one slot → exactly 1 succeeds, 1 row in the table.**
  (A correctness test, not a benchmark; no timing is claimed.)
- `status = 'cancelled'` without `cancelled_at` → 23514.
- Overlapping slots → 23P01. Second unreleased hold → 23505.

## What breaks if you remove…
| Line | Effect |
|---|---|
| `appointments_one_booked_per_slot` | Correctness depends only on app code; one race = double booking |
| `WHERE status = 'booked'` (full UNIQUE) | A cancelled slot could never be booked again |
| `slots_no_overlap` | A buggy generator could create 09:00–09:15 and 09:10–09:25 |
