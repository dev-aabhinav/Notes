# `apps/web/src/pages/doctor/DoctorDay.tsx`

## Purpose
The doctor's appointment list for a day (yesterday + next week in a `DateStrip`).

*Clinic analogy:* the printed sheet the receptionist hands the doctor every morning.

- `useDoctorProfile()` (exported, reused by Leave): `GET /api/doctor/profile` for the **clinic timezone**.
- `GET /api/doctor/appointments?date=` → rows with time range, patient name, status badge; header counts booked.
- Times formatted in the clinic's timezone, which is where the doctor works.
