# `.github/workflows/ci.yml`: continuous integration

## What this file is for

On every push to `main` and every pull request, GitHub starts a fresh Linux machine and runs all
checks. A red X on the commit means something is broken.

**Hostel analogy.** A strict inspector who, every time anyone changes anything in the hostel,
walks through every room with a checklist (lint, format, types, tests, build) before the change
is accepted.

## Block by block

- `on: push: branches: [main]` and `pull_request`: when it runs.
- `concurrency` with `cancel-in-progress`: if you push twice quickly, the older run is cancelled,
  which saves CI minutes and gives faster feedback on the newest commit.
- `permissions: contents: read`: the workflow's token can only read the repo (least privilege; a
  compromised step can't push code).
- `timeout-minutes: 15`: a hung test can't burn hours.
- **`services:`** starts `mongo:8.0` and `redis:7.4-alpine` containers next to the job, mapped to
  `localhost`. `options` adds Docker health checks, so steps wait until the databases answer.
  (The escaped quotes `\"ping\"` are needed because the command is nested inside YAML and a shell string.)
- `env: MONGO_URL_TEST`: tells `test/helpers/db.ts` where MongoDB is.
- `actions/checkout@v7`: clones the repo. `actions/setup-node@v7` with `node-version-file: .nvmrc`
  installs Node 22; `cache: npm` caches downloaded packages between runs.
- `npm ci`: clean install exactly from `package-lock.json`; fails if the lockfile and package.json disagree.
- Then, in order: **Lint** (zero warnings) → **Formatting** → **Type check** → **Tests** → **Build**.
  Cheap checks first, so obvious mistakes fail fast.

## What it does not do yet

Deploy. In M8 a deploy job is added that runs only if this job passes (ADR 0020).

---

## Updated in M3: images from a mirror
The first M3 push failed before any of our steps ran: GitHub's runner got `429 Too Many Requests`
from Docker Hub while pulling `mongo:8.0` (Docker Hub limits anonymous pulls, and CI runners share
IP addresses). A re-run failed the same way. Fix: pull the **same official images** from Amazon's
public mirror, `public.ecr.aws/docker/library/mongo:8.0` and `.../redis:7.4-alpine`. I compared
digests: the mirror's `mongo:8.0` has the identical `sha256:409c6c…` digest as Docker Hub's, so CI
tests exactly the same software.

**Image digest:** a hash of an image's content. Same digest = byte-for-byte the same image,
whatever registry served it. Tags like `8.0` can move; digests can't.

Lesson for interviews: a red CI isn't always your code. Read the failing step first (here
"Initialize containers", not "Test").

## Updated in M6: the e2e job

A second job, `e2e`, runs in parallel with `check`: MongoDB service, `npm ci`,
`npx playwright install --with-deps chromium` (the browser build matching the installed
`@playwright/test`, plus the Linux libraries it needs), `npm run e2e`, and on failure uploads the
HTML report (`actions/upload-artifact`, kept 7 days) so a failure can be inspected.

## Updated in M7
The check job sets `REDIS_URL_TEST: redis://localhost:6379`. The Redis service container was
already there, and now the scaling tests use it.

## Updated in M8: continuous deployment

### `concurrency.cancel-in-progress: ${{ github.event_name == 'pull_request' }}`
Before: a new push cancelled the older run on the same branch. Fine for tests, but on `main`
the old run might be in the middle of deploying. Now only pull-request runs are cancelled; runs on
`main` queue.

### New job `deploy-web`
- `needs: [check, e2e]` — runs only if both test jobs passed. **This is the CI gate.**
- `if: github.event_name == 'push' && github.ref == 'refs/heads/main'` — never on pull requests.
- `environment: production` — GitHub shows a deployment history and can later require approval.
- Secrets come in through `env:` from `secrets.VERCEL_*` (encrypted repository secrets; GitHub
  masks them in logs). `PRODUCTION_URL` is a plain repository **variable** (not secret).
- Step "Check deployment is configured": if any secret is empty, print a notice and write
  `ready=false` to `$GITHUB_OUTPUT`. Later steps have `if: steps.configured.outputs.ready == 'true'`.
  Why: before the accounts exist (and in forks, which never get secrets) the job should be green, not red.
  Why not a job-level `if` on secrets: GitHub doesn't allow `secrets` in a job's `if`.
- "Deploy to Vercel": Vercel's CLI **pinned** to `vercel@69.4.0`.
  - `pull` downloads the project's settings and production env vars (`VITE_SOCKET_URL`);
  - `build --prod` builds on the GitHub runner, from the exact commit that was tested;
  - `deploy --prebuilt --prod` uploads that output. "Build once, deploy what you tested."
- "Smoke test": `curl -fsS` the frontend's `/api/health/ready` (so it tests the rewrite too),
  18 tries × 10 s, because the free API may be asleep.

### Where is the API deploy?
Not in this file. `render.yaml` sets `autoDeployTrigger: checksPass`: Render itself watches `main`
and deploys only when this commit's GitHub checks are green. Same gate, one less secret.

```mermaid
flowchart LR
  P[push to main] --> C[check] & E[e2e]
  C & E --> D[deploy-web: Vercel]
  C & E -. checks green .-> R[Render deploys API]
```
