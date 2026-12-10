# `apps/web/src/lib/countdown.ts`

## Purpose
The ticking "4:59" while a slot is held.

*Clinic analogy:* the egg timer the receptionist turns over when she pencils
your name in: "you have five minutes to decide".

## Functions
- `secondsLeft(expiresAt, now)`: `Math.ceil` so 0.4 s left shows 1, not 0
  (it still is your hold). `Math.max(0, …)`: never negative.
- `formatCountdown(245)` → `4:05` (`padStart(2,'0')` for the seconds).
- `useCountdown(expiresAt)`: a hook. `setInterval` every second; the effect's
  cleanup `clearInterval` stops the timer when the hold changes or the page
  unmounts (otherwise timers pile up and leak).

## Important: the display is not the authority
The **server** decides expiry (`expires_at` vs Postgres `now()`). If the
user's clock is wrong, only the display is wrong; confirming too late gets a
clear `410 HOLD_EXPIRED` and the page asks them to pick again.

## Tests
`countdown.test.ts`: rounding up, never negative, m:ss format.
