# `apps/api/src/routes/admin.ts`

`GET /api/admin/clinic` (role `clinic_admin`): the admin's clinic and its doctor
count. Moved unchanged from M1's `staff.ts`; see the M1 notes for the
correlated subquery. Admin management screens come with M6.

## M4: failed jobs
- `GET /failed-jobs`: for every queue, `getFailedCount()` + `getFailed(0, 49)`;
  returns queue, id, name, data (ids only, so no personal data), reason,
  attempts, time. This is the **dead-letter** view: nothing fails silently.
- `POST /failed-jobs/:queue/:id/retry`: queue name validated with `z.enum`
  (400 otherwise), job must exist (404) and be failed (409), then `job.retry()`
  puts it back with fresh attempts → 202.
- `queues` is null in most tests → 503 `JOBS_UNAVAILABLE`.
- Failed jobs are system-wide; in this demo any clinic admin is also the operator.
Tests: `admin-jobs.test.ts` (real queues, a worker that always throws).

## M5
`GET /cache-stats` → `cache.stats()` (this process only).
