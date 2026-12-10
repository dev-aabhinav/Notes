# M6: Frontend dashboards and the Concurrency Lab

**Code:** dev-aabhinav/medislot `a3e854b` (CI green: check, e2e, docker) ·
**Tests:** 246 Vitest tests (34 files: API, worker, shared, web unit) + 12 Playwright browser tests

## What we built and why
- **React app** (React Router, Tailwind) with a demo banner on every page and a role-based menu.
- **Patient:** search doctors (filters in the URL), 14-day calendar in the
  clinic's timezone, **hold with a live 5-minute countdown**, confirm, cancel,
  reschedule (atomic move), join the waitlist when a day is full, accept offers.
- **Doctor:** day list, weekly hours editor (overlap validation), leave/holidays by clinic-local days.
- **Clinic admin:** clinic details, all bookings for a day, add/edit doctors
  (slot-length change rebuilds free slots), failed background jobs with retry, cache hit rate.
- **Concurrency Lab:** pick a free slot, fire 2–500 simultaneous holds with one
  or all four strategies, watch progress stream in, compare measured counts,
  latency and throughput, and see the **database-checked** double-booking count (always 0).
- **New API:** doctor's day, admin clinic/doctors/bookings, `POST /api/lab/runs` (NDJSON stream).
- **Browser tests** on desktop and a phone-sized screen, also in CI.

*Clinic analogy:* M0–M5 built the register, the receptionist and the
assistants. M6 builds the screens at the desk: the patient's kiosk, the
doctor's daily sheet, the manager's office, and a glass-walled demo room where
500 people rush the desk for one chair.

## Key decisions (ADR 0019)
1. **Plain React Router + tiny hooks** (`api`, `useAsync`, `useIdempotent`,
   context for the user) instead of TanStack Query/Redux: ~15 screens, every line explainable.
2. **Same Zod schemas** validate forms in the browser and bodies on the server.
3. **Same origin** (`/api` proxied): HttpOnly SameSite=Lax cookie works, no CORS.
4. **Idempotency key per user action**, reused only when the outcome is unknown.
5. **The Lab runs the storm inside the API** with the real strategy functions
   and streams NDJSON, because a browser can only open ~6 connections per host
   (it would measure the browser) and the booking rate limit would block it.
6. **Verdict from the database** (count holds + appointments after each storm), not app counters.
7. **Playwright** with its own `_e2e` database and Redis db 1.

## What we saw (local runs, load-test traffic)
In the e2e and screenshot runs on this container (100 requests × 4 strategies),
every strategy had **exactly 1 winner and 0 double bookings**. How the 99
losers were refused differed: pessimistic → all "saw it taken" (they queued
on the lock, then read it as held); optimistic → mostly "saw it taken", some
"lost the race" (UPDATE matched 0 rows); constraint → all "lost the race"
(unique index). Latency numbers were displayed but not recorded, so none are
quoted here: **Not measured yet** as a benchmark record (M7 does proper load testing).

## Trade-offs
- No client cache: pages refetch on visit (simple, always fresh; more requests).
- Route guards are convenience only; the API is the security boundary.
- Bundle ~470 kB before gzip (Zod shared with the API); code splitting later if needed.
- Lab: one run per slot per API process (in-memory lock); fine for one server.
- Lab latency includes waiting for one of 10 pooled connections: compares strategies, not capacity.

## How to run
```bash
docker compose up -d --wait && npm run db:migrate && npm run db:seed
npm run dev:api        # terminal 1
npm run dev:worker     # terminal 2 (emails → http://localhost:8025)
npm run dev:web        # terminal 3 → http://localhost:5173
```
Log in with the demo buttons on /login (patient, doctor, clinic admin; password `demo-password`).
Lab: log in, open Concurrency Lab, pick a slot, "Compare all four", 100 or 500, Fire.

## How to test
```bash
npm test                                   # everything incl. web unit tests
npx vitest run --project web               # web unit tests only
cd apps/web && npx playwright install chromium   # once
npm run e2e                                # browser tests (needs docker compose up)
```

## 10 interview questions
1. **How does the frontend stop a double booking?** It doesn't, and must not
   have to. It shows the database's answer: a hold either succeeds or returns
   409 "someone just took that slot", and the grid reloads.
2. **Walk through booking from the UI.** Pick slot → POST hold (idempotency key)
   → countdown from server `expiresAt` → confirm → appointments page. Expired → 410 → pick again.
3. **Why does the countdown not decide expiry?** The user's clock can be wrong;
   Postgres `now()` vs `expires_at` decides. The timer is only a display.
4. **When do you reuse an idempotency key?** Only when the first try's outcome
   is unknown (network error, 5xx). Success or a 4xx means the next click is a new action.
5. **How do you show times correctly for a clinic in another timezone?** API
   sends UTC; `Intl.DateTimeFormat` with the clinic's `timeZone`; "today" via
   `todayIn(tz)`; leave days converted with `zonedMidnight`.
6. **Why validate on both sides?** Browser for instant feedback; server because
   requests can bypass the page. One shared Zod schema keeps them identical.
7. **How did you avoid a stale search result overwriting a new one?** `useAsync`
   aborts the previous request when the deps change and ignores aborted answers.
8. **Why does the Lab run on the server?** Browser connection limits and the
   rate limit would distort it; server-side it uses the real strategy code, and the proof is a DB count.
9. **How does the progress stream work?** One POST; the response is NDJSON
   written as events happen; the browser reads `response.body` chunk by chunk,
   buffering partial lines (and partial UTF-8 characters).
10. **What do your browser tests cover that API tests can't?** Real clicking
    through React, routing and guards, a hold seen by a second logged-in patient,
    phone layout without sideways scroll, the Lab end to end.

## 5 teach-back questions (answer in your own words)
1. What exactly happens, screen by screen and request by request, when two patients click the same slot?
2. Why is `RequireRole` not a security feature, and what is?
3. Explain why leave "Monday to Wednesday" becomes Monday 00:00 to **Thursday** 00:00, and in which timezone.
4. Why can't the Lab send a 409 after it has started streaming, and what does it do instead?
5. What do "saw it taken" and "lost the race at write time" mean, and why are both safe?
