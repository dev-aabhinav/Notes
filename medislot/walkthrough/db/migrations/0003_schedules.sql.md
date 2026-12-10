# `db/migrations/0003_schedules.sql`

## Purpose
Weekly recurring availability and leave/holiday exceptions.

**Clinic analogy:** the timetable pinned in the doctor's room ("Mondays 9–1
and 5–8"), plus the notices "Closed 25 Dec" and "Dr Rao on leave next week".

## Concepts
- **Range type**: a value meaning "from A to B", e.g. `tstzrange` for
  timestamps. Supports `&&` = "overlaps".
- **`[)` bounds**: start included, end excluded. 09:00–13:00 and
  13:00–17:00 touch but don't overlap. The standard way to model time slots.
- **Exclusion constraint** (`EXCLUDE USING gist (a WITH =, r WITH &&)`):
  "no two rows may have equal `a` AND overlapping `r`". A UNIQUE constraint
  can only say "no two equal values"; it can't express "no overlap".

## Line by line
- `CREATE TYPE timerange AS RANGE (subtype = time)`: Postgres has no
  built-in time-of-day range, so we define one.
- `day_of_week smallint CHECK (0..6)`: 0 = Sunday, matching JavaScript's `getDay()`.
- `start_time time`, `end_time time`: **local** clock time, not UTC. "9 am
  every Monday" must stay 9 am even if the zone has daylight saving. (India
  doesn't, but the code shouldn't assume that.)
- `CHECK (start_time < end_time)`: also means a block can't cross midnight.
  Simplification: a night shift would be two blocks.
- `weekly_schedules_no_overlap`: same doctor + same weekday + overlapping
  times → rejected with error `23P01`.
- `schedule_exceptions` uses real `timestamptz` instants: leave is a specific
  period, not a recurring rule.

## Tests
`schema.test.ts`: 09:00–13:00 then 13:00–17:00 accepted, then 12:00–14:00
rejected with 23P01. Seed inserts 11 blocks per doctor (Mon–Fri two blocks,
Saturday morning).
