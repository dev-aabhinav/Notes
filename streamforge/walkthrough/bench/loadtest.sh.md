# `bench/loadtest.sh`

## What this file is for (plain English first)
Before a cinema chain opens, it holds **rehearsal screenings** in a
**separate rehearsal theatre**: a copy of the building with cardboard
customers, never the real one with real ticket holders. This script builds
that theatre. `up` makes a fresh, empty copy of the studio's records (a
database called `streamforge_loadtest`, plus its own Redis drawer, db 1),
fills it with cardboard films (the seeder), and opens its own front desk
(API) and editing room (worker). `k6` sends in the simulated crowd. `migrate`
swaps in new code while keeping the same cardboard films, so "before" and
"after" are compared on the same data. `down` closes the theatre.

```mermaid
flowchart LR
  up[up] --> B[build api, worker, loadseed]
  B --> D[(DROP + CREATE streamforge_loadtest,<br/>FLUSHDB Redis 1)]
  D --> M[api migrate] --> S[loadseed: 5,000 fixture videos]
  S --> C[generate 20 s test clip once]
  C --> R[start api + worker, pids in bench/.run]
  R --> A[sign up loadtest admin, make-admin]
  k6[k6 script] --> K[docker run grafana/k6 --network host] --> L[bench/.run/name.log + .json]
  mig[migrate] --> B2[rebuild, api migrate, restart; data kept]
```

## Concepts introduced here
- **Isolation**: the test environment changes `DATABASE_URL` and `REDIS_URL`
  by text surgery (`${DATABASE_URL%/*}` = "everything before the last /"),
  so the same `.env` points at a different database name.
- **`TRUSTED_PROXY_HOPS=1`**: the API believes the last `X-Forwarded-For`
  address, so each simulated client gets its own rate limits.
- **Running k6 from Docker**: `--network host` lets k6 reach `localhost`;
  `-u uid:gid` makes its output files ours; scripts are mounted read-only.
- **`--summary-export`**: k6 writes its end-of-run numbers as JSON next to
  the text log.
- **`SKIP_BUILD=1`**: keep binaries already in `bench/.bin`, so a "before"
  run can use binaries built from an older commit.

## Block by block
- Header comment: the four subcommands and the isolation promise.
- `set -euo pipefail`, `cd` to the repo root, load `.env`.
- Exports: load-test database and Redis, proxy hops, worker concurrency
  (default 1), a throwaway admin account (fine to hard-code: it only exists
  in the throwaway database).
- `psql()`: runs psql inside the Postgres container against the `postgres`
  database (you cannot drop the database you are connected to).
- `stop()`: kills the API and worker by the pids this script saved, and only
  those.
- `build()` / `start()`: build three binaries; start API and worker with
  `nohup`, append logs, wait up to 10 s for `/readyz`.
- `migrate)`: stop, build, `api migrate`, start. Data kept.
- `up)`: stop, build (unless `SKIP_BUILD`), fresh logs, drop and recreate the
  database `WITH (FORCE)` (disconnects anything still connected), flush
  Redis db 1, migrate, seed, make the test clip with FFmpeg's `testsrc2`
  pattern once, start, sign up the admin with labelled headers, `make-admin`.
- `k6)`: run id (default: UTC timestamp), output name `<script>-<runid>`,
  `docker run ... k6 run --summary-export ...`, output teed to the log.
- `down)`: stop.

## Tests
None automated (needs Docker and the stack). Exercised by every M9 run;
`bash -n` checks its syntax.

## What would break if removed
Every M9 workload. Worse: without it, the easy way to load test is against
the development database, mixing fake rows into real work.
