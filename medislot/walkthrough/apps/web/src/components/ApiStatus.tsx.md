# `apps/web/src/components/ApiStatus.tsx`

Footer dot: green "All systems running" / red "Unavailable: redis" / "API not
reachable", from `/api/health/ready` via `health.ts` (the M0 helper, now moved
out of the old placeholder page). Useful on free hosting where the API sleeps.
The `cancelled` flag ignores a late answer after unmount (StrictMode mounts twice in dev).
