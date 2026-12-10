# `apps/api/src/routes/doctor.ts`

## Purpose
Everything a doctor manages about their own availability (role `doctor`,
under `/api/doctor`). Replaces M1's `staff.ts` (split into `doctor.ts` and `admin.ts`).

| Route | What |
|---|---|
| `GET /profile` | Own profile + clinic (now includes `clinicTimezone`) |
| `GET /schedule` | Weekly blocks as `HH:MM` |
| `PUT /schedule` | Replace the whole weekly schedule, rebuild slots |
| `GET /exceptions` | Current + upcoming leave |
| `POST /exceptions` | Add leave/holiday, rebuild slots |
| `DELETE /exceptions/:id` | Remove own leave, rebuild slots |

## Design points
- `router.use(requireRole('doctor'))` guards every route.
- `myDoctorId(userId)` finds the doctor profile of the **logged-in** user. No
  route accepts a doctor id from the client, so one doctor can't edit
  another's schedule.
- **PUT replaces everything.** "Here is my full weekly schedule" is simpler and
  safer than patching single blocks: what's saved is exactly what was on screen.
  HTTP PUT means "replace", PATCH would mean "modify part".
- Every write is **one transaction**: delete old blocks → insert new →
  `rebuildFutureSlots`. A failure anywhere leaves the old schedule and slots untouched.
- Overlapping blocks are rejected by the Zod schema (clear 400 message)
  *and* by the database exclusion constraint (safety net).
- `DELETE … WHERE id = $1 AND doctor_id = me`: someone else's leave id simply
  matches nothing → 404. Not 403, which would confirm the id exists.
- `numDeletedRows === 0n`: Kysely returns a `bigint` (`0n` is bigint zero).
- `hhmm('09:00:00')` → `'09:00'`: Postgres `time` → API format.
- Responses include `{ removed, created, bookingsOutsideSchedule }` so the
  dashboard (M6) can say "3 patients are booked outside your new hours".

## Tests (`doctor-schedule.test.ts`)
Blocks listed as HH:MM; PUT to Sundays-only leaves only Sunday slots; overlapping
PUT → 400 and old schedule intact; booked slot survives "no schedule" and is
reported; patients get 403; leave removes slots in range and DELETE restores
the exact count; other doctor's leave → 404; no-offset timestamp → 400.

## M5
After schedule PUT and leave add/remove commit: `cache.invalidateDoctors([doctorId])`.

## M6
`GET /appointments?date=`: the doctor's day (all statuses) as `DayAppointmentDto`
rows with patient names, using the clinic-local day boundaries. Tests: `dashboards.test.ts`.

## M7 change
`idParams` schema hoisted to module level (built once, not per request); see catalog.ts.
