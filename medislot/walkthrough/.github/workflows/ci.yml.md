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
