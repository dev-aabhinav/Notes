# `packages/shared/src/schedule.ts`

Zod schemas for schedules, leave, search and availability, shared with the
doctor dashboard (M6).

- `timeOfDaySchema`: regex `^([01]\d|2[0-3]):[0-5]\d$`, 00:00–23:59, zero-padded.
- `weeklyBlockSchema` + `.refine(start < end)`: zero-padded `HH:MM` strings
  compare correctly as text (`'09:00' < '13:00'`), so no parsing needed.
- `putWeeklyScheduleSchema.superRefine`: sort blocks by day and start, then
  any block starting before the previous one ends (same day) is an overlap.
  `superRefine` can add several issues, each pointing at the offending block
  (`path: ['blocks', index]`). Touching blocks are allowed. Max 50 blocks.
- `createExceptionSchema`: `z.iso.datetime({ offset: true })` **requires** a
  timezone offset (`+05:30` or `Z`). `'2030-01-07T00:00:00'` alone is ambiguous:
  midnight where? Comparisons use `Date.parse` (real instants), not text,
  because `'…+05:30'` and `'…Z'` strings don't sort correctly as text. Max 90 days.
- `doctorSearchQuerySchema`: query strings are always text, so `limit`/`offset`
  use `z.coerce.number()`; defaults 20/0, caps 50/10 000.
- `availabilityQuerySchema`: `date` must be `YYYY-MM-DD` (`z.iso.date()`).

Tests: `schedule.test.ts` (block rules, overlap in any order, empty schedule
allowed, offset required, instant comparison, 90-day cap).
