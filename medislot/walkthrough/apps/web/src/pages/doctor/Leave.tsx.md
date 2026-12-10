# `apps/web/src/pages/doctor/Leave.tsx`

## Purpose
Add or remove leave/holidays as whole **clinic-local days**.

## The conversion (the subtle part)
The API stores instants. "Off 7–9 Jan" becomes:
- `startsAt = zonedMidnight('2030-01-07', clinicTz)` (00:00 on the 7th, clinic time)
- `endsAt = zonedMidnight(addDays('2030-01-09', 1), clinicTz)` (00:00 on the 10th: the end is **exclusive**)
So a doctor in Kolkata and an admin browsing from London mean the same days.

## Details
- Validation: last day ≥ first day; then `createExceptionSchema` (max 90 days).
- `POST /api/doctor/exceptions` → "N free slots removed", plus a warning if
  booked appointments fall inside ("contact those patients"; they are not auto-cancelled).
- List of current/upcoming leave with **Remove** → slots come back.
