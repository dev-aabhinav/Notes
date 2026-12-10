# `apps/web/src/lib/format.ts`

## Purpose
Dates, times and money in one place. The API sends **UTC ISO strings** and
**whole paise**; this file converts them for people at the very last moment.

*Clinic analogy:* the clock and price board in the waiting room, set to the
clinic's local time, while the register keeps everything in one standard form.

## Functions
- `formatTime(iso, tz)`, `formatDateTime(iso, tz)`: `Intl.DateTimeFormat`
  with an explicit `timeZone`. The same instant prints as 9:00 am in Kolkata and
  3:30 am UTC. We pass the **clinic's** timezone on calendars ("9 am at the clinic").
- `formatDay('2030-01-07')`: a date with no time. Formatted as **noon UTC** in
  UTC so it can't slip to the previous day in a timezone behind UTC.
- `rupees(paise)`: `Intl.NumberFormat('en-IN', { currency: 'INR' })`. Whole
  rupees show no decimals. Money stays integer paise everywhere else (no float rounding).
- `todayIn(tz)`: `toLocaleDateString('en-CA', { timeZone })`: the en-CA locale
  formats as `YYYY-MM-DD`. "Today" depends on where you are: 20:00 UTC is already tomorrow in India.
- `addDays`, `nextDays`: arithmetic on `YYYY-MM-DD` done in UTC, so daylight
  saving can't make a day 23 or 25 hours.
- `zonedMidnight(date, tz)`: the real instant of local midnight. Used for leave
  ("off from Monday" = from Monday 00:00 *clinic time*). How: guess midnight
  UTC, measure the timezone's offset at that instant (`offsetMs`, via
  `formatToParts`), subtract; do it twice so it's right next to a DST change.
- `WEEKDAYS`: index 0 = Sunday, same as Postgres `EXTRACT(DOW)` and the API.

## Why no date library (date-fns, Luxon, Day.js)?
`Intl` covers formatting in any timezone. The only hard part is local
midnight → instant, which is ~20 lines here and fully tested.

## Tests
`format.test.ts`: month/year ends, "today" across timezones, midnight in
Kolkata, UTC and New York in winter (UTC-5) and summer (UTC-4).
