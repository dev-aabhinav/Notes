# `apps/worker/src/all-in-one.ts` (M8)

## Purpose
Entry point for the free deployment: the API **and** one BullMQ worker in one
container (`dockerCommand` in render.yaml).

*Clinic analogy:* in a small clinic the receptionist also makes the reminder
calls between patients; a big clinic hires an assistant (separate worker service).

## Why
Render's free plan has web services but no free background workers. Demo
job volume is tiny, so sharing one 0.1-CPU container is fine. With real users:
run `main.ts` as its own service again (same image, one command).

## How (line by line)
1. `if (cluster.isPrimary)`: only the first process starts the worker:
   load worker env → `startWorker()` → `onShutdown(() => worker.stop())`.
2. `await import('@medislot/api/cluster')`: start the API.
   - `WEB_CONCURRENCY=1`: cluster.ts imports server.ts → API in this same process.
   - `WEB_CONCURRENCY=2`: cluster.ts forks; forks run **this file** again
     (`process.argv[1]`), but `isPrimary` is false there → no second worker.
     So: N API processes, **exactly 1 worker**. (Tested.)
3. SIGTERM → API stops taking requests → hooks → worker finishes its job → exit 0.

## Dynamic `import()` instead of top-level imports
The forks never load the worker code at all, and the order (worker first,
then API) is explicit.

## Tested by `apps/worker/test/all-in-one.test.ts`
Spawns the real process twice (1 and 2 API processes), waits for "listening"
and "worker started", checks `/api/health/ready` = 200, sends SIGTERM, and
asserts: one "worker started", one "Worker stopped" **before** "Shutdown complete", exit code 0.
