# `apps/api/src/db/seed.ts`

## Purpose
Wipes the data and loads fake demo data: 3 clinics (one admin each), 8 doctors
with weekly schedules, 3 patients. All accounts use password `demo-password`.

## Honesty and safety
- All names are invented and marked "(demo)"; emails use `example.com`, a
  domain reserved for documentation that can't receive mail.
- No health information of any kind is stored.

## Block by block
- `db.transaction().execute(async (trx) => …)`: everything inside uses
  `trx`; if anything throws, the whole seed is rolled back.
- `TRUNCATE users, clinics, idempotency_keys RESTART IDENTITY CASCADE`:
  empties these tables and, via CASCADE, every table referencing them
  (doctors, schedules, slots, appointments…). Faster than DELETE.
- `consultation_fee_paise: d.feeRupees * 100`: rupees → paise.
- Schedules: Mon–Fri 09:00–13:00 and 17:00–20:00, Saturday 09:00–13:00 →
  11 blocks per doctor, in clinic local time.
- Each user gets its own `hashPassword` call → own salt, even with the same password.
- `slug('Dr Meera Iyer')` → `meera.iyer` for the email.

## Used by
`npm run db:seed` (CLI, `scripts/seed.ts`), `rbac.test.ts`, and in M8 the
demo reset button.

## Tests
`rbac.test.ts`: 3 clinics, 8 doctors, 88 schedule blocks; seeding twice works.

## M2 change
After inserting doctors and schedules, the seed calls `generateSlots` for
today−1 … today+15 (`horizonDays`, default 14), inside the same transaction.
A fresh seed on 2026-12-10 created 2552 slots. Returns `{ users, doctors, slots }`.
