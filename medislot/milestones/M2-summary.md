# M2 summary: schedules, slot generation and doctor search

## 1. What was built and why
- **Slot generation** (`services/slots.ts`): one `INSERT … SELECT` turns weekly
  clinic-local rules into UTC slot rows. Postgres converts times with `AT TIME ZONE`
  (DST-correct). Leave is skipped, past times are skipped, and it's idempotent
  (`ON CONFLICT DO NOTHING` + no-overlap constraint). Horizon: `SLOT_HORIZON_DAYS` = 14.
- **Rebuild on change** (`rebuildFutureSlots`): locks the doctor row, deletes
  unused future slots, regenerates, and reports bookings now outside the schedule
  (never auto-cancels).
- **Doctor APIs**: view/replace weekly schedule (PUT replaces all), list/add/delete
  leave and holidays. Always the logged-in doctor's own data.
- **Public browsing**: clinics, specialties, doctor search (specialty, clinic,
  name, date, pagination, next free slot), doctor profile, day availability with
  free/taken flags.
- **One definition of "bookable"**: future, available, no unexpired hold, not
  booked. Expired holds count as free without any cleanup job.
- **Clinic-local days** for search/availability; API returns UTC + clinic timezone.
- `npm run slots:generate`; seed now creates upcoming slots.
- ADR 0014; ARCHITECTURE and API.md updated.

```mermaid
sequenceDiagram
    participant Dr as Doctor
    participant API
    participant PG as Postgres
    Dr->>API: PUT /api/doctor/schedule {blocks}
    API->>API: Zod: valid times, no overlaps
    API->>PG: BEGIN
    API->>PG: SELECT doctor FOR UPDATE (serialise edits)
    API->>PG: DELETE old blocks; INSERT new blocks
    API->>PG: DELETE future unused slots
    API->>PG: INSERT … SELECT generate_series … AT TIME ZONE … ON CONFLICT DO NOTHING
    API->>PG: COUNT booked appointments outside new schedule
    API->>PG: COMMIT
    API-->>Dr: {removed, created, bookingsOutsideSchedule}
```

## 2. Verified results (run during M2)
| Check | Result |
|---|---|
| lint / format / typecheck | pass |
| `npm test` | 15 files, 105 tests pass (first run) |
| IST conversion | Mon 09:00–10:00, 15 min → 03:30Z, 03:45Z, 04:00Z, 04:15Z |
| DST spring forward (New York, 01:00–04:00, 60 min) | 2 slots |
| DST fall back (same) | 3 slots (ambiguous 01:00 → standard time), none overlapping |
| Generation run twice | 2nd run inserted 0 |
| Fresh seed (2026-12-10) | 2552 slots for 8 doctors; `slots:generate` right after → 0 new |
| Manual: search cardiologist → next slot; availability for a day | correct, times in UTC + `Asia/Kolkata` |
| GitHub Actions, commit `90e0a0e` | success |

Performance numbers (query latency, generation speed): **Not measured yet.**

## 3. Key decisions and trade-offs
| Decision | Trade-off accepted |
|---|---|
| Materialised slot rows | Storage + a nightly top-up job; in exchange rows can be locked/constrained (M3) |
| Generation in SQL, Postgres tz database | Logic lives in a big SQL statement, harder to read than JS for some |
| Idempotent via ON CONFLICT + exclusion constraint | Silent skips: a misconfigured schedule produces "0 created", not an error |
| PUT replaces whole schedule | Client must send all blocks every time |
| Never auto-cancel bookings on schedule change | Doctor must handle conflicts (count reported) |
| Fall-back DST: ambiguous time → later offset | One repeated hour per year may not be offered (no Indian impact) |
| Search computes next slot per doctor (LATERAL) | Fine for 8 doctors; caching in M5 if measurements show a need |
| Public browsing without login | Anyone can see availability (fake data; no patient info exposed) |

## 4. How to run
```bash
docker compose up -d --wait
npm run db:migrate && npm run db:seed
npm run dev:api
curl 'localhost:4000/api/doctors?specialty=cardiologist'
curl 'localhost:4000/api/doctors/<id>/availability?date=2026-12-11'
```

## 5. How to run tests
`npm test`. Slot tests use fixed 2030 dates, so they don't depend on today.

## 6. Ten interview questions with model answers
1. **Why store slots as rows instead of computing them from the schedule?**
   To prevent double booking I need something concrete to lock and constrain:
   a row per slot with a unique/exclusion constraint and a version. Computed
   slots have nothing to lock. Cost: a nightly job and some storage.
2. **How do you convert "Monday 9 am in the clinic" to UTC?**
   In Postgres: `(date + time) AT TIME ZONE clinic.timezone`. The date plus time
   is a wall-clock timestamp; `AT TIME ZONE` interprets it in that IANA zone and
   returns the instant, using Postgres's timezone database including DST rules.
3. **What happens on DST change days?**
   I convert block start and end to UTC first, then step in real minutes. On
   spring forward the block is physically an hour shorter → fewer slots. On fall
   back, an ambiguous start resolves to the later offset, so one repeated hour
   isn't offered. Slots never overlap. Tested with New York; India has no DST.
4. **How is slot generation idempotent?**
   `ON CONFLICT DO NOTHING` on the insert. It also respects the
   `slots_no_overlap` exclusion constraint, so re-running skips existing or
   overlapping slots. The nightly job can run twice or be retried safely.
5. **What happens to bookings when a doctor changes hours or adds leave?**
   Inside one transaction I lock the doctor row, delete only unused future
   slots, regenerate, and count booked appointments now outside availability.
   Bookings are never cancelled automatically; the doctor sees the count.
6. **Why lock the doctor row when rebuilding?**
   Two simultaneous edits would interleave their deletes and inserts.
   `SELECT … FOR UPDATE` makes the second wait until the first commits, so each
   rebuild sees a consistent state.
7. **How do you define a "free" slot?**
   One SQL fragment: future, status available, no unreleased hold whose
   `expires_at` is in the future, no booked appointment. An expired hold counts
   as free immediately, even if the cleanup job hasn't run, so correctness
   doesn't depend on Redis or workers.
8. **How does "date" work when users and clinics are in different zones?**
   A date means the clinic-local calendar day; I compute its start/end as UTC
   instants with `AT TIME ZONE` and filter `[start, end)`. The API returns UTC
   plus the clinic timezone, and the browser formats for the viewer.
9. **How do you stop a search box from matching everything with `%`?**
   I escape `%` and `_` before building the `ILIKE` pattern, and the text is
   sent as a parameter. A user typing `%` searches for a literal percent sign.
10. **Why does pagination order end with `id`?**
    Without a unique tie-breaker, rows with equal sort keys can come back in a
    different order per query, so `LIMIT/OFFSET` pages could repeat or skip doctors.

## 7. Five teach-back questions (answer these in chat)
1. In the generation query, why are the block's start and end converted to UTC
   *before* `generate_series` steps through them? What would go wrong on a DST
   day if we stepped in local time instead?
2. A patient holds a slot, closes the browser, and the cleanup job is down.
   Five minutes later, does the slot show as available? Point to the exact SQL
   condition that decides it.
3. Dr Iyer has a booked appointment next Tuesday and then changes her schedule
   to "Sundays only". Walk through what `rebuildFutureSlots` does to that slot
   and what the API response tells her.
4. Why does `/api/doctors/:id/availability?date=2030-01-07` return a slot that
   starts at `2030-01-07T18:00Z`, but not one at `2030-01-07T18:30Z`?
5. What does `ON CONFLICT DO NOTHING` protect against here, and why is it safe
   to run the nightly generation job twice?
