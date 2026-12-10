# `apps/api/src/routes/catalog.ts`

## Purpose
Public browsing (no login): `/api/clinics`, `/api/specialties`,
`/api/doctors` (search), `/api/doctors/:id`, `/api/doctors/:id/availability`.
Like a clinic's notice board: anyone can look; booking (M3) needs login.

## Doctor search query, explained
- **`LEFT JOIN LATERAL (… ORDER BY starts_at LIMIT 1) next ON true`**: for
  each doctor, find their earliest bookable slot. LATERAL = the subquery runs
  per doctor row and can use `d`. LEFT = doctors with no free slot still appear
  (with `next` = NULL). Served by the `slots (doctor_id, starts_at)` index.
- Optional filters: `($param::text IS NULL OR column = $param)`. One query
  handles every combination; values are always parameters (no SQL injection).
- `lower(d.specialty) = lower($specialty)`: case-insensitive exact match.
- Name search uses `ILIKE '%' || text || '%'` (case-insensitive substring), after
  escaping `%` and `_`. Otherwise a user typing `%` would match everyone. (Tested.)
- `?date=`: `dayFilter` limits `next` to that clinic-local day, and
  `next.id IS NOT NULL` drops doctors with nothing free that day.
- `ORDER BY next.starts_at ASC NULLS LAST, full_name, id`: soonest free first;
  `id` last makes the order **stable**, so `LIMIT/OFFSET` pages never repeat or skip a doctor.
- `limit` max 50, `offset` max 10 000: a client can't ask for the whole table.
- Response reshapes `nextSlotId/nextSlotStartsAt` into `nextAvailableSlot` or `null`.

## Availability
- Looks up the doctor's clinic timezone first (404 if no doctor).
- Returns **all** future slots that local day with `available` computed by
  `bookableSlot`, so the calendar can grey out taken ones.
- Times are UTC (`Date` → ISO string in JSON) + `timezone`; the browser formats
  them in the viewer's zone (default Asia/Kolkata) using `Intl.DateTimeFormat`.

## Validation
Query strings go through Zod (`doctorSearchQuerySchema`, `availabilityQuerySchema`);
path ids through `z.uuid()`: a bad id is 400, a valid-but-unknown id is 404.
Without the uuid check, Postgres would throw "invalid input syntax for type uuid" → 500.

## Tests (`catalog.test.ts`)
Clinics + distinct specialties; specialty filter (case-insensitive) with future
next slot; clinic filter (3 at Lotus); name filter; `%` literal; date filter
returns only the Monday doctor with the right first slot; bad limit/date/uuid
→ 400; unknown doctor 404; local-day grouping; held/booked unavailable, expired hold available.

## M5: cached availability
The availability route now calls `deps.cache.getOrLoad(id, date, () => loadAvailability(id, date))`
and sets `X-Cache: HIT|MISS`. The 404 for an unknown doctor is thrown inside
`loadAvailability`, so it's never cached. The response shape is unchanged.

## M7 changes
- `GET /doctors` → `deps.searchCache.getOrLoad(q, () => searchDoctors(q))` and sets `X-Cache: HIT|MISS`. The query moved into `searchDoctors(q)` so the cache can call it.
- `idParams` Zod schema **hoisted** to module level. Building a schema inside the
  handler cost ~21.8 µs per request vs ~0.3 µs to reuse one: small, but it was in the CPU profile at 2,000 req/s.
