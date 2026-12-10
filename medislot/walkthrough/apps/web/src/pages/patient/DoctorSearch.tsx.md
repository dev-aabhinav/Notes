# `apps/web/src/pages/patient/DoctorSearch.tsx`

## Purpose
Find a doctor by name, specialty, clinic and "free on" date.

## Details
- **Filters live in the URL** (`useSearchParams`): bookmarkable, shareable,
  and the back button restores the previous search. Changing a dropdown
  updates the URL at once; the name box updates on submit (no request per keystroke).
- Specialties and clinics load in parallel (`Promise.all`) for the dropdowns.
- Results: `GET /api/doctors?…&limit=12&offset=…`, keyed on `query.toString()`
  so `useAsync` reloads (and aborts the old request) when filters change.
- Cards show clinic, fee (`rupees`), slot length and **next free slot**
  (server sorts soonest-free first). Link carries `?date=` if one was chosen.
- Paging: Previous/Next by offset; Next is disabled when a page comes back short.
- Empty state: "No doctors match. Try another day, or clear some filters."
- Exports `DoctorListItem` type (reused by the Lab page).
