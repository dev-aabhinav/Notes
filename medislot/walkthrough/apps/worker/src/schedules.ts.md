# `apps/worker/src/schedules.ts`

`registerSchedules(queues, timezone)` uses `queue.upsertJobScheduler(id, repeat, template)`:

| id | repeat | job |
|---|---|---|
| sweep-expired | `every: 60000` | release expired holds/offers |
| schedule-reminders | cron `5 * * * *` (hourly at :05) | re-queue reminders |
| generate-slots | cron `30 0 * * *`, `tz: Asia/Kolkata` | top up slots |
| purge-idempotency-keys | cron `0 3 * * *`, tz | delete old keys |

- **Cron**: `minute hour day-of-month month day-of-week`. `30 0 * * *` = 00:30 every day.
- **`tz`**: without it "00:30" would mean UTC (06:00 IST).
- **Upsert = idempotent**: every worker calls this at startup; Redis keeps one
  scheduler per id, so 3 workers don't run the sweep 3 times. Tested in
  `pipeline.test.ts` (registering twice → 4 schedulers).
- Why not `setInterval` in the worker? Lost on restart and duplicated per
  process; BullMQ schedules live in Redis and create normal jobs (with retries).

## M8 change
`registerSchedules(queues, tz, { sweepEverySeconds })`: the sweep interval is a setting (60 s locally, 300 s in production).
