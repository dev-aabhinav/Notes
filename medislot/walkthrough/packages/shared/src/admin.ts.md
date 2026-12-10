# `packages/shared/src/admin.ts`

Clinic admin and dashboard shapes, shared so the admin forms validate exactly like the API.
- `feePaise`: integer 0–₹10,000 **in paise** (no floats for money).
- `slotMinutes`: 10/15/20/30/60 only (divide an hour, so slots line up).
- `createDoctorSchema` (name, email, first password, specialty, fee, slot length, bio default '').
- `updateDoctorSchema`, `updateClinicSchema`: `.partial()` + `.refine(at least one key)` → PATCH semantics with "Nothing to update" error.
- `dayQuerySchema`: `?date=YYYY-MM-DD`.
- Types `AdminDoctorDto`, `DayAppointmentDto` (one row of "who sees whom that day").
