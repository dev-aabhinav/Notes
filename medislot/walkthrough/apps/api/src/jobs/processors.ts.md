# `apps/api/src/jobs/processors.ts` and `jobs/index.ts`

## processors.ts
`createProcessors(deps)` returns one function per queue. BullMQ calls it with
a `Job`; it switches on `job.name` and calls the handler.
- Return value → saved as the job's **result** (seen in Redis / admin tools).
- Thrown error → failed **attempt** → retried with backoff.
- Unknown job name → **`UnrecoverableError`**: BullMQ skips the remaining
  attempts and moves it to the failed list at once. Retrying a typo 5 times is pointless.

`job.data as JobPayloads[...]` is a type assertion: Redis gives back untyped
JSON; the producer is the only writer, so the shape is trusted.

## index.ts
Public surface of `@medislot/api/jobs` (declared in `apps/api/package.json`
`exports`). The worker imports DB setup, migrations (for its test DB),
notifications, handlers, processors, producer, queues from here, never deep paths.

Why do handlers live in the API package? One copy of the booking/waitlist
logic, used by both processes (ADR 0016). The worker is "just the runner".
Works without a build step because npm symlinks the workspace and Node strips
types from files outside `node_modules` (the symlink resolves to `apps/api/src`).
