# `apps/api/src/scripts/demo-reset.ts` (M8)

## Purpose
`npm run demo:reset`: wipe the public demo and reload the fake data. Run
nightly by `.github/workflows/demo-reset.yml` (03:00 India time).

*Clinic analogy:* the night cleaner wipes the whiteboard and puts the appointment book back to page one.

## Why
Anyone can sign up on the demo. A nightly wipe means junk accounts and
bookings never pile up, and anything a visitor typed (even if they ignore the
"no real health information" banner) is gone within a day.

## Steps
1. **Refuses** unless `DEMO_RESET_CONFIRM=reset-demo-data` (destructive: you must type the phrase).
2. `seed(db)`: the same function as `db:seed` (TRUNCATE users, clinics,
   idempotency keys CASCADE, then insert fake clinics/doctors/patients/slots), in one transaction.
3. `invalidateAll()` on the availability cache, so nobody sees yesterday's slot grid.
4. Does **not** touch job queues: queued jobs carry only ids; the handler
   re-reads Postgres, finds nothing, does nothing (M4's design pays off).

## Why GitHub Actions and not a worker schedule?
The worker sleeps with the free Render service most of the night. Actions runs on time regardless, and connects straight to Neon.

## Tests (`apps/api/test/demo-reset.test.ts`)
No phrase → exit 1 and the visitor's account still exists. With phrase → the
visitor is gone, and every remaining email ends in `@example.com`.

## M9 change
The work moved to `services/demo-reset.ts` (`resetDemo`), shared with the footer button.
