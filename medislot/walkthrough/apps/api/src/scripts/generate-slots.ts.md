# `apps/api/src/scripts/generate-slots.ts`

`npm run slots:generate`: tops up slots for all doctors for the next
`SLOT_HORIZON_DAYS` days. Idempotent: run it as often as you like; it reports
`Created 0 new slots` when nothing is missing. In M4 the worker calls the same
`generateSlots` nightly, so the horizon keeps moving forward.
