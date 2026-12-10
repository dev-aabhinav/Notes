# `db/migrations/0002_clinics_doctors.sql`

## Purpose
`clinics`, `clinic_admins` (which admin runs which clinic) and `doctors`
(profile linked to a user account and a clinic).

## Concepts
- **Foreign key** (`REFERENCES`): the value must exist in the other table.
  `ON DELETE CASCADE` deletes dependants too; `ON DELETE RESTRICT` refuses the delete.
- **Index**: a sorted lookup structure (like a book's index) that makes
  `WHERE` filters fast. Postgres does **not** index foreign keys automatically.

## Line by line
- `clinics.timezone`: weekly schedules are local wall-clock times; this
  zone converts "Monday 09:00" into a real UTC instant for each date (M2).
- `clinic_admins.user_id PRIMARY KEY`: an admin manages exactly one clinic.
- `doctors.user_id UNIQUE`: one doctor profile per account.
- `doctors.clinic_id … ON DELETE RESTRICT`: deleting a clinic that still
  has doctors fails, instead of silently deleting doctors and their appointments.
- `consultation_fee_paise integer CHECK (>= 0)`: money in the smallest unit,
  as an integer. Floats can't store 0.1 exactly (`0.1 + 0.2 = 0.30000000000000004`).
  ₹500 is stored as 50000.
- `slot_duration_minutes … BETWEEN 5 AND 120`: per-doctor slot length from the brief.
- `doctors_clinic_specialty_idx (clinic_id, specialty)`: for "cardiologists
  at this clinic" (M2). Column order matters: it also serves "all doctors at
  this clinic", but not "all cardiologists anywhere", hence the second index.

## Tests
`rbac.test.ts`: seed creates 8 doctors linked to 3 clinics; doctor profile
returns fee 50000 paise; admin sees doctorCount 3 for their clinic.
