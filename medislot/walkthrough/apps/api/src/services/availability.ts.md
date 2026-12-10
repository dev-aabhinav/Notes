# `apps/api/src/services/availability.ts`

## `bookableSlot(alias)`
Returns an SQL fragment that is true when a slot can be booked right now:
future, `status = 'available'`, **no unreleased hold with `expires_at > now()`**,
no `booked` appointment. Defined once and used by search and availability, so
"free" means the same thing everywhere.

Key point: an expired hold that nobody cleaned up yet counts as **free**,
because the check uses `expires_at > now()` instead of trusting a cleanup job.
That's the "correctness never depends on Redis/jobs" rule in practice
(tested: "marks held and booked slots unavailable, but not expired holds").

`sql.ref(alias)` inserts a column/table reference safely (quoted identifier),
not a value.

## `localDayStart(date, tzColumn)` / `localDayEnd`
`'2030-01-07'::date::timestamp AT TIME ZONE tz` = midnight of that date in the
clinic's zone, as a UTC instant. For IST: `2030-01-06T18:30Z`. End = next
midnight. Search and availability filter `starts_at >= start AND < end`
(half-open, `[)`), so a slot at exactly midnight belongs to the new day.

Test: slots at 18:00Z (23:30 IST Jan 7) and 18:30Z (00:00 IST Jan 8) land on
Jan 7 and Jan 8 respectively, even though both are Jan 7 in UTC.

## M3 change
`bookableSlot` now accepts `status IN ('available', 'held')`. A slot whose hold
expired still has `status = 'held'` until something tidies it, and it must
count as free immediately. The real decision is the hold row's `expires_at`.
(Before M3 no holds were ever created, so this case couldn't happen yet.)
