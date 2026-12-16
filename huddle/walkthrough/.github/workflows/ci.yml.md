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
