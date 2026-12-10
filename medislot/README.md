# MediSlot — private learning notes

> **Code:** `dev-aabhinav/medislot` (currently private; make public when ready).
> **These notes are private.** Interview prep and teach-back material never go in the code repo.
> **Rule:** every number comes from something actually run. Not run yet → **Not measured yet.**

## What MediSlot is (one line)
A doctor appointment booking platform where two patients can never get the same
slot, even with hundreds booking at once: enforced by PostgreSQL, sped up with
Redis, with background jobs for holds, reminders and the waitlist.

## The analogy used everywhere: a busy clinic reception desk
| Engineering | Clinic |
|---|---|
| Slot | A chair in the doctor's room at a given time |
| Hold | Receptionist writes your name on a sticky note for 5 minutes |
| Booking | Writing the appointment in the register, in pen |
| Row lock | Receptionist covers that line of the register while writing |
| Queue jobs | To-do list on the reception wall |
| Cache | Whiteboard showing free slots |
| Cache invalidation | Wiping the whiteboard when the register changes |

## Architecture (after M7)
```mermaid
flowchart LR
    B["Browser (React)"] -- "/api/*" --> API["API (Express 5)"]
    API --> PG[("PostgreSQL")]
    API --> R[("Redis")]
    W["Worker (BullMQ)"] --> R
    W --> PG
```

## Reading order
1. [ROADMAP.md](ROADMAP.md): milestones M0–M9 and the planned timeline
2. [milestones/M0-summary.md](milestones/M0-summary.md), [milestones/M1-summary.md](milestones/M1-summary.md), [milestones/M2-summary.md](milestones/M2-summary.md), [milestones/M3-summary.md](milestones/M3-summary.md), [milestones/M4-summary.md](milestones/M4-summary.md), [milestones/M5-summary.md](milestones/M5-summary.md), [milestones/M6-summary.md](milestones/M6-summary.md), [milestones/M7-summary.md](milestones/M7-summary.md)
3. [GLOSSARY.md](GLOSSARY.md): look up any term
4. Walkthroughs, in this order (the order a request travels):
   - Config & tooling: [package.json](walkthrough/package.json.md) · [tsconfig.base.json](walkthrough/tsconfig.base.json.md) · [eslint.config.js](walkthrough/eslint.config.js.md) · [vitest.config.ts](walkthrough/vitest.config.ts.md) · [.env.example](walkthrough/.env.example.md) · [docker-compose.yml](walkthrough/docker-compose.yml.md)
   - API: [server.ts](walkthrough/apps/api/src/server.ts.md) → [config/env.ts](walkthrough/apps/api/src/config/env.ts.md) → [lib/dependencies.ts](walkthrough/apps/api/src/lib/dependencies.ts.md) → [app.ts](walkthrough/apps/api/src/app.ts.md) → [routes/health.ts](walkthrough/apps/api/src/routes/health.ts.md) → [lib/with-timeout.ts](walkthrough/apps/api/src/lib/with-timeout.ts.md)
   - Database (M1): [0001_users](walkthrough/db/migrations/0001_users.sql.md) → [0002_clinics_doctors](walkthrough/db/migrations/0002_clinics_doctors.sql.md) → [0003_schedules](walkthrough/db/migrations/0003_schedules.sql.md) → **[0004_slots_holds_appointments](walkthrough/db/migrations/0004_slots_holds_appointments.sql.md)** → [0005_waitlist_idempotency](walkthrough/db/migrations/0005_waitlist_idempotency.sql.md) · [migrate.ts](walkthrough/apps/api/src/db/migrate.ts.md) · [types.ts](walkthrough/apps/api/src/db/types.ts.md) · [database.ts](walkthrough/apps/api/src/db/database.ts.md) · [seed.ts](walkthrough/apps/api/src/db/seed.ts.md) · [scripts](walkthrough/apps/api/src/scripts/migrate.ts.md)
   - Auth (M1): [shared auth.ts](walkthrough/packages/shared/src/auth.ts.md) → [password.ts](walkthrough/apps/api/src/lib/password.ts.md) → [sessions.ts](walkthrough/apps/api/src/lib/sessions.ts.md) → [middleware/auth.ts](walkthrough/apps/api/src/middleware/auth.ts.md) → [routes/auth.ts](walkthrough/apps/api/src/routes/auth.ts.md) · [errors.ts](walkthrough/apps/api/src/lib/errors.ts.md) · [validate.ts](walkthrough/apps/api/src/lib/validate.ts.md)
   - Schedules, slots & search (M2): [shared schedule.ts](walkthrough/packages/shared/src/schedule.ts.md) → **[services/slots.ts](walkthrough/apps/api/src/services/slots.ts.md)** → [services/availability.ts](walkthrough/apps/api/src/services/availability.ts.md) → [routes/doctor.ts](walkthrough/apps/api/src/routes/doctor.ts.md) → [routes/catalog.ts](walkthrough/apps/api/src/routes/catalog.ts.md) · [routes/admin.ts](walkthrough/apps/api/src/routes/admin.ts.md) · [generate-slots](walkthrough/apps/api/src/scripts/generate-slots.ts.md) · [test fixtures](walkthrough/apps/api/test/helpers/fixtures.ts.md)
   - Booking & concurrency (M3): [shared booking.ts](walkthrough/packages/shared/src/booking.ts.md) → [routes/bookings.ts](walkthrough/apps/api/src/routes/bookings.ts.md) → [middleware/idempotency.ts](walkthrough/apps/api/src/middleware/idempotency.ts.md) → [strategies/types + index](walkthrough/apps/api/src/booking/strategies/types.ts.md) → [common](walkthrough/apps/api/src/booking/strategies/common.ts.md) → **[pessimistic](walkthrough/apps/api/src/booking/strategies/pessimistic.ts.md)** → **[optimistic](walkthrough/apps/api/src/booking/strategies/optimistic.ts.md)** → [constraint](walkthrough/apps/api/src/booking/strategies/constraint.ts.md) → [serializable](walkthrough/apps/api/src/booking/strategies/serializable.ts.md) → [booking/service.ts](walkthrough/apps/api/src/booking/service.ts.md) · [bench-booking](walkthrough/apps/api/src/scripts/bench-booking.ts.md) · [tests](walkthrough/apps/api/test/strategies-and-bookings.test.ts.md)
   - Background jobs & waitlist (M4): [0006 migration](walkthrough/db/migrations/0006_jobs_notifications.sql.md) → [jobs/queues](walkthrough/apps/api/src/jobs/queues.ts.md) → **[jobs/producer](walkthrough/apps/api/src/jobs/producer.ts.md)** → **[jobs/handlers](walkthrough/apps/api/src/jobs/handlers.ts.md)** → [processors + index](walkthrough/apps/api/src/jobs/processors.ts.md) → [email + SMS](walkthrough/apps/api/src/notifications/email.ts.md) → [notifier](walkthrough/apps/api/src/notifications/notifier.ts.md) → **[waitlist/service](walkthrough/apps/api/src/waitlist/service.ts.md)** → [routes/waitlist](walkthrough/apps/api/src/routes/waitlist.ts.md) · [shared waitlist](walkthrough/packages/shared/src/waitlist.ts.md) · Worker: [main](walkthrough/apps/worker/src/main.ts.md) → **[workers](walkthrough/apps/worker/src/workers.ts.md)** → [schedules](walkthrough/apps/worker/src/schedules.ts.md) · [env](walkthrough/apps/worker/src/env.ts.md) · Tests: [API](walkthrough/apps/api/test/m4-tests.md) · [worker (crash, retries, shutdown)](walkthrough/apps/worker/test/worker-tests.md)
   - Caching & rate limits (M5): **[cache/availability-cache](walkthrough/apps/api/src/cache/availability-cache.ts.md)** → [routes/catalog (cached route)](walkthrough/apps/api/src/routes/catalog.ts.md) → **[middleware/rate-limit](walkthrough/apps/api/src/middleware/rate-limit.ts.md)** → [routes/auth (login limits)](walkthrough/apps/api/src/routes/auth.ts.md) · [bench-availability](walkthrough/apps/api/src/scripts/bench-availability.ts.md) · [tests](walkthrough/apps/api/test/m5-tests.md)
   - Tests setup: [global setup + context](walkthrough/apps/api/test/helpers/context.ts.md)
   - Shared: [index.ts](walkthrough/packages/shared/src/index.ts.md) · [health.ts](walkthrough/packages/shared/src/health.ts.md)
   - Web foundations (M6): [main.tsx](walkthrough/apps/web/src/main.tsx.md) → **[App.tsx (routes)](walkthrough/apps/web/src/App.tsx.md)** → **[lib/api](walkthrough/apps/web/src/lib/api.ts.md)** → [auth/AuthProvider](walkthrough/apps/web/src/auth/AuthProvider.tsx.md) → [components/Layout](walkthrough/apps/web/src/components/Layout.tsx.md) → [components/ui](walkthrough/apps/web/src/components/ui.tsx.md) · [lib/use-async](walkthrough/apps/web/src/lib/use-async.ts.md) · **[lib/use-idempotent](walkthrough/apps/web/src/lib/use-idempotent.ts.md)** · [lib/format (timezones, money)](walkthrough/apps/web/src/lib/format.ts.md) · [lib/countdown](walkthrough/apps/web/src/lib/countdown.ts.md) · [lib/form](walkthrough/apps/web/src/lib/form.ts.md) · [health.ts](walkthrough/apps/web/src/health.ts.md) · [ApiStatus](walkthrough/apps/web/src/components/ApiStatus.tsx.md) · [vite.config.ts](walkthrough/apps/web/vite.config.ts.md)
   - Patient (M6): [DoctorSearch](walkthrough/apps/web/src/pages/patient/DoctorSearch.tsx.md) → **[DoctorDetail (hold, confirm, waitlist, reschedule)](walkthrough/apps/web/src/pages/patient/DoctorDetail.tsx.md)** → [HoldPanel](walkthrough/apps/web/src/components/HoldPanel.tsx.md) · [DateStrip](walkthrough/apps/web/src/components/DateStrip.tsx.md) · [SlotGrid](walkthrough/apps/web/src/components/SlotGrid.tsx.md) → [Appointments](walkthrough/apps/web/src/pages/patient/Appointments.tsx.md) · [Home](walkthrough/apps/web/src/pages/Home.tsx.md) · [Login](walkthrough/apps/web/src/pages/Login.tsx.md) · [Signup](walkthrough/apps/web/src/pages/Signup.tsx.md) · [NotFound](walkthrough/apps/web/src/pages/NotFound.tsx.md)
   - Doctor (M6): [routes/doctor (day endpoint)](walkthrough/apps/api/src/routes/doctor.ts.md) → [DoctorDay](walkthrough/apps/web/src/pages/doctor/DoctorDay.tsx.md) → [WeeklySchedule](walkthrough/apps/web/src/pages/doctor/WeeklySchedule.tsx.md) → [Leave](walkthrough/apps/web/src/pages/doctor/Leave.tsx.md)
   - Admin (M6): [shared admin.ts](walkthrough/packages/shared/src/admin.ts.md) → [routes/admin (M6 section)](walkthrough/apps/api/src/routes/admin.ts.md) → [ClinicOverview](walkthrough/apps/web/src/pages/admin/ClinicOverview.tsx.md) → [Doctors](walkthrough/apps/web/src/pages/admin/Doctors.tsx.md) → [FailedJobs](walkthrough/apps/web/src/pages/admin/FailedJobs.tsx.md)
   - Concurrency Lab (M6): [shared lab.ts](walkthrough/packages/shared/src/lab.ts.md) → **[lab/service](walkthrough/apps/api/src/lab/service.ts.md)** → [routes/lab (streaming)](walkthrough/apps/api/src/routes/lab.ts.md) → [lib/lab-stream](walkthrough/apps/web/src/lib/lab-stream.ts.md) → **[ConcurrencyLab page](walkthrough/apps/web/src/pages/lab/ConcurrencyLab.tsx.md)**
   - Frontend tests (M6): [web unit tests](walkthrough/apps/web/src/lib/tests.md) · [playwright.config](walkthrough/apps/web/playwright.config.ts.md) · **[browser specs](walkthrough/apps/web/e2e/specs.md)** · [prepare-e2e-db](walkthrough/apps/api/src/scripts/prepare-e2e-db.ts.md) · [API tests](walkthrough/apps/api/test/m6-tests.md)
   - Load testing (M7): [k6 scripts](walkthrough/bench/k6/scripts.md) → [seed-load-users](walkthrough/apps/api/src/scripts/seed-load-users.ts.md) → **[cluster.ts](walkthrough/apps/api/src/cluster.ts.md)** → [lab/service (advisory lock)](walkthrough/apps/api/src/lab/service.ts.md) → **[cache/search-cache](walkthrough/apps/api/src/cache/search-cache.ts.md)** → [env (M7 section)](walkthrough/apps/api/src/config/env.ts.md) · [server.ts](walkthrough/apps/api/src/server.ts.md) · [catalog](walkthrough/apps/api/src/routes/catalog.ts.md) · [Dockerfile](walkthrough/Dockerfile.md) · [M7 tests](walkthrough/apps/api/test/m7-tests.md)
   - Shipping: [Dockerfile](walkthrough/Dockerfile.md) · [ci.yml](walkthrough/.github/workflows/ci.yml.md)
5. The ADRs in the code repo: `docs/adr/` (why each technology)

INTERVIEW_PREP.md is written in M9, once there are measured results to talk about.
