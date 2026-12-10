# `bench/k6/*` (M7): the load-test scripts

k6 = a load-testing tool: you write JavaScript, it runs it with many **virtual
users (VUs)** in Go (not Node). We run it from its Docker image
(`npm run k6 -- /k6/<script>.js`), so nothing to install.

*Clinic analogy:* a fire drill with stand-in actors and a stopwatch at every desk.

## `lib.js`
- `BASE_URL` (default `http://localhost:4000`).
- `loginMany(n)`: logs in load-test patients in `setup()`. Each login gets its
  **own cookie jar** — bug we hit: a shared jar sent patient 1's cookie with patient
  2's login, the API replaced the session, and half the storm got 401.
- `asPatient(session)`, `newKey()` (Idempotency-Key), `dayFromToday`, `pick`.

## `booking-storm.js`
- N VUs, **one iteration each** (`per-vu-iterations`), all wait until a common
  `startAt` timestamp, then hold the **same slot**.
- Counters: `holds_won`, `holds_refused` (409), `holds_unexpected` (anything else).
- Threshold `holds_won: count==1` → k6 exits non-zero if 0 or 2+ won.
- Then `verify-no-double-booking.sql` counts slots with more than one live claim in the database (must be 0).

## `browsing.js`
- **Arrival rate**, not VUs: `ramping-arrival-rate` starts N requests per second
  whatever the latency (VUs model would slow down when the server slows — hiding the problem).
  `-e STAGES=1000,2000 -e STEP=30s`.
- Mix: 40% search, 20% doctor profile, 40% availability calendar. Anonymous.

## `mixed.js`
- Two scenarios at once: `browse` (as above) + `book` (patients: hold → 80% confirm / 20% release → 30% of confirmed cancel).
- Measures what browsers do to bookers' latency.

## Thresholds trick
`http_req_duration{name:hold}: ['max>=0']` always passes but makes k6 print a
separate latency line per endpoint (the `name` tag) in the summary.

## Reading results
`med`, `p(95)` = half / 95% of requests were faster than this. p95 matters more
than average: one patient in 20 waits that long.
