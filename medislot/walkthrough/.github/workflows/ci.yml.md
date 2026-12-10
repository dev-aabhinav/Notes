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

## M8: the `deploy` job (continuous deployment)
- `needs: [check, e2e, docker]` + `if: push to main`: deploys only when everything is green, never from a PR.
- `concurrency: deploy-production`, `cancel-in-progress: false`: one deploy
  at a time; a newer push waits (cancelling half-way through migrations would be bad).
- `environment: production`: secrets live in a GitHub environment (can add required reviewers later).
- **Skip step:** if secrets aren't set yet, prints why and passes (so CI stays green before accounts exist).
- Steps, in this order and why:
  1. `npm run db:migrate` against Neon. First, because new code may need new columns. Rule: migrations only **add** (old code must run on the new schema for a minute).
  2. `curl -X POST $RENDER_DEPLOY_HOOK_URL`: Render builds the image and swaps instances when healthy.
  3. `scripts/wait-for-deploy.ts`: polls `/api/health/live` until `commit == $GITHUB_SHA` (max 15 min).
  4. `vercel pull/build/deploy --prebuilt --prod`: built on the CI runner, only the output uploaded. After the API, so the new frontend never calls an old API.
  5. `scripts/smoke-test.ts` through the public URL.
- `vercel@68` pinned: a new major CLI can't change behaviour silently.
