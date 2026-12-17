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
