# `scripts/check.sh`

## What this file is for
One command that runs every check. CI runs the same script, so there is no "works on my machine" gap.

## Line by line

**`#!/usr/bin/env bash`**: run with bash, wherever it is installed.

**`set -euo pipefail`**
- `-e`: stop at the first failing command.
- `-u`: using an undefined variable is an error.
- `-o pipefail`: `a | b` fails if `a` fails, not only if `b` does.
- *If removed:* the script could print "All checks passed" after a failure. For a check script, that is the worst possible bug.

**`cd "$(dirname "$0")/.."`**: go to the repo root, so it works from any folder.

**`PROMETHEUS_IMAGE="prom/prometheus:v3.17.0"`**: must match the version in Docker Compose (M1/M2), because rules should be tested by the version that runs them.

**`promtool() { docker run --rm ... "$@" }`**: a function standing in for an installed program.
- `--rm`: delete the container afterwards.
- `-v ...:ro`: share the config folder read-only.
- `--entrypoint promtool`: run promtool instead of the Prometheus server.
- `"$@"`: pass on all arguments, with spaces preserved.

**Order:** lint, Python tests, config check, rule tests. Quick checks come first, so mistakes show up sooner.

**The `for` loop** picks up new `*_test.yml` files automatically.

## Added in M1
The script now starts a temporary PostgreSQL for the collector's database tests and checks the Compose file. See `reconcile-and-smoke.md`, last section.

## Added in M3
`amtool check-config` for Alertmanager, and `inhibition_test.sh`. See `alert-tests.md`.
