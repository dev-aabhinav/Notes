# `apps/api/src/services/slots.ts`

## Purpose
- `generateSlots(db, { from, to, doctorId? })`: turn weekly rules into real
  slot rows for a date range. Returns how many were created.
- `rebuildFutureSlots(trx, doctorId, horizonDays)`: after a schedule/leave
  change, throw away unused future slots and generate again.
- `isoDate(offset)`: 'YYYY-MM-DD' helper.

**Clinic analogy:** each evening the receptionist reads every doctor's weekly
timetable and the leave notices, and draws the chairs for the coming days into
the register. Chairs already taken are never rubbed out.

## The generation query, piece by piece
```sql
INSERT INTO slots (doctor_id, starts_at, ends_at)
SELECT d.id, s.starts_at, s.starts_at + d.duration
```
One statement inserts every slot for every doctor and day. No loop in JavaScript,
no round trip per slot.

- `make_interval(mins => slot_duration_minutes) AS duration`: the doctor's
  slot length as an SQL `interval`.
- `WHERE $doctorId::uuid IS NULL OR doctors.id = $doctorId`: the optional
  filter pattern: pass NULL for "all doctors".
- `generate_series($from::date, $to::date, interval '1 day') AS day(local_day)`:
  one row per calendar day. **`generate_series`** produces a sequence of rows,
  like a `for` loop inside SQL.
- `JOIN weekly_schedules w ON … w.day_of_week = extract(dow FROM day.local_day)`:
  keep only blocks for that weekday (`dow`: 0 = Sunday).
- `CROSS JOIN LATERAL generate_series(start_utc, end_utc - duration, duration)`:
  **LATERAL** lets the inner `generate_series` use columns from the current
  row (that day, that block, that doctor). It produces the start of each slot.
- **The timezone step**: `(day.local_day::date + w.start_time) AT TIME ZONE c.timezone`.
  `date + time` gives a timestamp *without* a zone ("2030-01-07 09:00").
  `AT TIME ZONE 'Asia/Kolkata'` means "this wall-clock time, in Kolkata", and
  returns the real instant (`03:30Z`). Postgres uses its built-in tz database.
- Start and end are converted **before** stepping, so steps are real minutes.
  On a DST spring-forward day the block is physically shorter → fewer slots.
- `end - duration` as the series end: the last slot must *end* by the block
  end; a partial slot is dropped (25-min slots in a 60-min block → 2 slots).
- `WHERE s.starts_at > now()`: no past slots.
- `NOT EXISTS (… tstzrange(e.starts_at, e.ends_at) && tstzrange(slot) …)`:
  skip any slot that even partly overlaps leave.
- `ON CONFLICT DO NOTHING`: if a row would break a unique *or exclusion*
  constraint (an identical or overlapping slot already exists), skip it
  silently. This is what makes generation **idempotent**: run it twice,
  second run inserts 0.
- `result.numAffectedRows` is a `bigint` → `Number(...)`.

## `rebuildFutureSlots`
1. `SELECT … FOR UPDATE` on the doctor row: a **row lock**. If two schedule
   edits for one doctor arrive at once, the second waits until the first
   commits. (First use of the M3 locking idea, in a simple place.)
2. `DELETE` future slots that are `available`, have **no appointment row at
   all** (appointments reference slots with RESTRICT, even cancelled ones, to
   keep history), and no active hold.
3. `generateSlots` for that doctor, today−1 to today+horizon+1 (padding so UTC
   vs local "today" never leaves a gap; past slots are filtered anyway).
4. Count future **booked** appointments now inside leave or outside every
   weekly block, so the doctor is told. They are **not** cancelled automatically:
   cancelling a patient's booking is a human decision.

Must be called inside a transaction (callers pass `trx`): if generation fails,
the delete is rolled back too.

## Edge cases (tested)
IST conversion; weekday filtering over 2 weeks; 25-min leftover dropped;
idempotent rerun; partial leave overlap; past dates → 0; one doctor only;
DST spring-forward (2 slots) and fall-back (ambiguous 01:00 resolves to the
later, standard-time offset → 3 slots, no overlap).

## What breaks if you remove…
| Piece | Effect |
|---|---|
| `AT TIME ZONE c.timezone` | 09:00 treated as 09:00 UTC = 14:30 IST: every slot 5h30m late |
| `ON CONFLICT DO NOTHING` | Second run fails on the exclusion constraint; nightly job crashes |
| `FOR UPDATE` in rebuild | Two simultaneous edits interleave delete/insert unpredictably |
| `NOT EXISTS appointments` in delete | Delete fails with FK violation (RESTRICT) as soon as any slot was ever booked |
