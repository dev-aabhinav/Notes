# `apps/api/src/routes/staff.ts`

## Purpose
The first role-protected endpoints, proving RBAC end to end:
- `GET /api/doctor/profile` (doctor): own profile + clinic name.
- `GET /api/admin/clinic` (clinic_admin): own clinic + doctor count.

## Notes
- `router.use(requireRole('doctor'))` at the top protects every route in the
  router. Adding a route later can't forget the check.
- `res.locals.user!.id`: `!` is safe because `requireRole` already guaranteed a user.
- Queries are scoped to the logged-in user (`WHERE doctors.user_id = me`), so a
  doctor can only ever see **their own** profile. Never trust an id from the URL
  for "my" data.
- `innerJoin` = SQL `JOIN`: rows only where both sides match.
- `'doctors.consultation_fee_paise as consultationFeePaise'`: rename to
  camelCase for JSON in SQL itself.
- `doctorCount` uses a **correlated subquery** (`SELECT count(*) FROM doctors
  WHERE doctors.clinic_id = clinics.id`) in the same query. `count` arrives as a
  string → `Number(...)`.

## Tests
`rbac.test.ts` (6 route tests).
