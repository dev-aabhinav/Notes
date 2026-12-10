# `apps/api/test/helpers/fixtures.ts`

Tiny builders for tests that need their own setup instead of the seed:
`createDoctor(db, { timezone, slotMinutes, blocks })`, `createPatient(db)`,
`slotTimes(db, doctorId)`.

Why: DST tests need a clinic in `America/New_York`; boundary tests need exact
slot times. Tests use **fixed 2030 dates** so results never depend on today's date
(2030-01-07 is a Monday; 2030-03-10 and 2030-11-03 are the US DST change Sundays).
Random email suffixes avoid unique-email clashes when one test creates several doctors.
