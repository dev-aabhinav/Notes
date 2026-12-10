# `apps/api/src/scripts/migrate.ts` and `scripts/seed.ts`

Command-line entry points, run with `npm run db:migrate` / `npm run db:seed`
(which load `.env` via `--env-file-if-exists`).

- Both read only `DATABASE_URL`, so they can run as a deploy step before the API starts.
- `max: 1`: a script needs one connection.
- **Top-level `await`**: allowed in ES modules; no wrapper function needed.
- `process.exitCode = 1` instead of `process.exit(1)` in migrate: lets
  `finally { pool.end() }` run before Node exits with the failure code.
- **seed refuses production**: `NODE_ENV=production` without
  `ALLOW_SEED=true` → exit. Seeding deletes everything; it must never run by accident.
