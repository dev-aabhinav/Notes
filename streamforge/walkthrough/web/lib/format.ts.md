# `web/lib/format.ts`

## What this file is for (plain English first)
Little translators from raw numbers to what people read on a poster:
`61000` → "1:01", `1234` → "1.2K views", a timestamp → "5 minutes ago",
`6012` ms → "6.0 s".

## Concepts introduced here
- **Pure function**: same input, same output, no clock, no network. That
  is why `timeAgo` takes `now` as an argument instead of calling
  `Date.now()` itself: the test can pass any time, and React components
  get "now" from `useNow` (see `hooks/useNow.ts.md`).
- **Rounding down for counts**: 999,999 views must not display as
  "1000K"; 1,999 is "1.9K", not "2K". Overstating counts is a small lie.
- **Relative import** (`./player/format`, not `@/lib/...`): Vitest is not
  configured with Next's `@/` alias, and lib files are imported by tests.

## Block by block
- `formatDuration(ms)`: reuses the player's `formatTime` so the card and
  the player clock agree. `null` (not probed yet) → `""`.
- `formatViews(n)`: "1 view" only for exactly 1; under 1000 the exact
  number; then K or M with one decimal below 10 (1.2K) and none above (12K),
  always floored.
- `timeAgo(iso, now)`: walks units from years down to minutes and returns
  the first with a whole count ≥ 1; otherwise "just now". `Math.max(0, ...)`
  turns a time slightly in the future (the viewer's clock is behind the
  server's) into "just now" instead of "-3 seconds ago". Months are 30 days
  and years 365: good enough for a label.
- `formatElapsed(ms)`: for the pipeline durations: under 1 s in ms, under a
  minute with one decimal, else "2 min 05 s". Non-finite or negative → "".

## Tests (`format.test.ts`)
Six tests: duration like the player clock, singular "1 view", K/M rounding
down, largest whole unit, clock skew → "just now", ms/s/min.

## What would break if removed
Every card and the pipeline view would show raw numbers.

## M7 changes
- `formatWatchTime(ms)`: "45 s", "12 min", "3.4 h": rounded for a
  dashboard tile, not a stopwatch.
