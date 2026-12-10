# `.github/workflows/ci.yml`

## Purpose
**Continuous Integration**: on every push to `main` and every PR, GitHub
runs all checks on a fresh machine. Red CI = don't deploy.

## Jobs
**`check`**
- `services:` starts real Postgres 16 and Redis 7 containers next to the job,
  with healthchecks, so integration tests run against real software.
- `actions/checkout`: get the code. `actions/setup-node` with
  `node-version-file: .nvmrc` (same Node as local) and `cache: npm`.
- `npm ci`: install exactly the lock file; fails if `package.json` and the
  lock file disagree.
- Then `lint` → `format:check` → `typecheck` → `test` → `build`. Any failure
  stops the job.

**`docker`**: builds the production image to prove the `Dockerfile` still works.
It isn't pushed anywhere yet (M8 adds deploy).

`concurrency` + `cancel-in-progress`: two quick pushes cancel the older run.

## Verified
First run on commit `bd0876d`: success.

## M1 change
New step `npm run db:migrate` (after typecheck) proves the migrations apply to
an empty database. The API tests' global setup also migrates a separate
`medislot_test` database. First M1 run on commit `4cdb907`: success.

## M6: `e2e` job
Its own Postgres + Redis services, `npm ci`, `npx playwright install --with-deps chromium`
(the browser matching the installed Playwright, plus Linux libraries), `npm run e2e`.
On failure, uploads `apps/web/test-results` (traces) for 7 days. Three jobs now
run in parallel: check, e2e, docker.
