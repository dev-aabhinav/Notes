# `apps/web/src/pages/doctor/WeeklySchedule.tsx`

## Purpose
Edit repeating weekly hours ("Monday 09:00–13:00"). Save replaces the whole week.

- Loads `GET /api/doctor/schedule`, copies it into editable state (`useEffect` on `loaded.data`).
- Rows: day select, `<input type="time" step=300>` (5-minute steps) for from/to, Remove; **Add block**.
- **Save** validates with `putWeeklyScheduleSchema` (same as API): start < end
  and **no overlaps on the same day**. The error is shown under the offending row
  (`errors['blocks.1']`).
- `PUT /api/doctor/schedule` → server regenerates future slots; the page reports
  "N new slots, M free slots removed", and warns if existing bookings now fall
  outside the hours (they are **kept**; we never cancel a patient silently).
