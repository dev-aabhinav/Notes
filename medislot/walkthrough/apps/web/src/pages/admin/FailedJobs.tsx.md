# `apps/web/src/pages/admin/FailedJobs.tsx`

## Purpose
The "dead letter" list from M4: background jobs (emails, reminders, waitlist
offers) that failed every retry. Nothing fails silently.

- `GET /api/admin/failed-jobs` → name, queue, failure reason, attempts, time, payload (ids only, no personal data).
- **Retry** → `POST /api/admin/failed-jobs/:queue/:id/retry` (id is `encodeURIComponent`-ed).
- 503 `JOBS_UNAVAILABLE` (queue not configured) shows as an error with Try again.
- Empty state: "No failed jobs".
