# `apps/api/src/routes/demo.ts` (M9)

## Purpose
The public demo's **Reset demo data** button.
- `GET /api/demo` → `{ resetEnabled }` (the footer asks before showing the button).
- `POST /api/demo/reset` → wipe and reload the fake data.

*Clinic analogy:* a "reset the waiting room" switch by the door. Anyone can
flip it, but it has a 10-minute timer, so nobody can keep flipping it while others are inside.

## Guards, in order (and why that order)
1. **Off unless `DEMO_RESET_BUTTON=on`** → 404. It wipes the database, so it must be switched on deliberately (render.yaml), never by default.
2. **JSON only** (`req.is('application/json')`) → 415. No login is needed, so
   a hostile website could try to make visitors' browsers press it with an
   invisible HTML form (a CSRF-style trick). HTML forms can't send JSON to
   another site without a CORS preflight, which we never allow. Checked before
   the rate limit, so such attempts don't use up the budget.
3. **Global rate limit**: key `'all'` = one budget for the whole site, 1 per 10 minutes → 429 with Retry-After.
4. `resetDemo()` (services/demo-reset.ts), then clear the caller's cookie (their user row no longer exists).

## Why no login?
Demo passwords are public, so requiring login would protect nothing; the real protection is the global limit.

## Tests (`apps/api/test/demo-route.test.ts`)
Off → 404 and data untouched; a form post → 415 and data untouched; JSON → 200, visitor gone, 8 demo doctors, cookie cleared; a second press from another IP → 429.
