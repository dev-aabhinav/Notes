# `simulator/__main__.py`

## What this file is for
The command-line entry point. `python -m simulator ...` runs this file
(`__main__.py` is what Python executes when a *package* is run with `-m`).
Commands: `seed`, `run --mode MODE`, `forever`.

## Concepts
- **`argparse` sub-commands**: `add_subparsers(dest="command", required=True)`
  gives `git`-style commands, each with its own options and `--help`.
- **`raise SystemExit(main())`**: the process exit code is `main`'s return value
  (0 = success). `sys.exit(message)` prints the message and exits with code 1.
- **Exponential backoff**: wait 2, 4, 8, ... seconds between retries (capped
  at 60) so a slow-starting server isn't hammered.

## Block by block
- **`_required(name)`**: passwords have no defaults; missing → exit with a clear
  message (same fail-fast rule as `pipeline/config.py`).
- **`build_plan(...)`**: maps a mode name to a planner. A separate function so a
  unit test can check every mode (`test_every_cli_mode_builds_a_plan`).
- **`_report`**: prints one JSON line per run: `{"run": "spike", "seconds":
  60.1, "login_ok": 193, ...}`. JSON lines are easy to read in logs and to parse
  later for measurements.
- **`main`**:
  - Builds `KeycloakApi` from environment variables. `KEYCLOAK_URL` defaults to
    `http://localhost:8080` for running from your laptop; Compose sets
    `http://keycloak:8080`.
  - **Residents depend only on `SIM_SEED`**, so `seed`, `run` and `forever`
    all agree on who exists, even when started as separate containers.
  - `seed`: create residents (idempotent), print how many were new.
  - `run`: plan with `--seed` (or `SIM_SEED`) and run once.
  - `forever`: seed with up to 10 attempts and backoff (Keycloak may still be
    importing even after it reports healthy), then loop: each 10-minute chunk
    uses a **different seed** (`base_seed * 1_000_003 + chunk`, a large prime
    multiplier so chunk seeds never collide with other seeds), so traffic
    doesn't repeat identically, yet the whole sequence is reproducible.
  - The `for ... else` construct: the `else` runs only if the loop finished
    *without* `break`, i.e. all 10 seed attempts failed → exit code 1, and
    Docker's restart policy restarts the container.

## How to run
```bash
# from your laptop (stack running, .env loaded into the shell)
set -a; . ./.env; set +a; export KEYCLOAK_URL=http://localhost:8080
python -m simulator run --mode brute-force --minutes 1 --success
# or inside Docker
docker compose run --rm simulator run --mode admin --seed 7
```

## M7: the `spray` mode (added 2026-12-23)
- `MODES` gains `"spray"`, and `build_plan` maps it to
  `plan_spray(rng, residents, duration_s)`. `--minutes` sets the duration,
  and the 15 accounts are spread across it.
- Run: `docker compose run --rm simulator run --mode spray --minutes 2`. The
  output is `{"login_failed": 15, "run": "spray", "seconds": 112.4}` (live,
  2026-12-23 09:58Z).
- The imports were re-sorted by ruff (`I001`) when `plan_spray` was added.

## M9: the spike crowd (added 2026-12-23)
- **Who exists.**
  ```python
  regulars = int(os.environ.get("SIM_RESIDENTS", "60"))
  crowd = spike_crowd(regulars, seed=base_seed)
  residents = crowd[:regulars]
  ```
  The regulars are taken *from* the crowd, which makes the prefix
  relationship visible in the code, not only in a test.
- **`seed` and `forever` create the whole crowd** (600 Keycloak users). The
  first run after the upgrade created the 540 new ones. When I ran `seed`
  right after restarting the always-on `simulator` service, both seeded at
  once: one created 258, the other 282. `create_user` answers Keycloak's
  HTTP 409 ("already exists") by returning False, not by failing, so
  concurrent seeding is safe. A check against
  Keycloak's `user_entity` confirmed all 600 exist.
- **`build_plan(..., crowd=...)`** passes the crowd to `spike` only. Normal,
  quiet, brute-force, spray and admin still use the 60 regulars, so normal
  traffic is unchanged from M8. `crowd or residents` keeps old callers
  working.
- **Test:** `test_build_plan_sends_the_spike_to_the_crowd`.
  - A spike plan must include people beyond the regulars; a normal plan
    mustn't.
  - Mistyped usernames (`<name>x`, which produce `user_not_found`) are
    mapped back with `removesuffix("x")`. Without that, the typo names
    looked like "new people", and a mutation that sent the spike back to the
    regulars **survived**. I caught it by running the mutation, then fixed
    the assertion; now the mutation fails the test.
