# `chaos/scenarios.py`, `stack.py` and `__main__.py`

## `scenarios.py`
A list of faults. Each has `inject`, `undo`, the alert we expect and a time limit.

**The rule for every `undo`:** safe to repeat, and safe if there was no fault (*idempotent*).

| Fault | How | Why this way |
|---|---|---|
| Attacks | A separate container | Stopping it never touches normal traffic |
| `db-slowdown` | Toxiproxy adds 100 ms | No restart, exact start time |
| `db-outage`, `keycloak-crash` | `docker compose kill` | A crash does not say goodbye; `stop` would |
| `db-blocked` | Toxiproxy closes the link | The database is fine and still unreachable |
| `cpu-pressure` | `docker update --cpu-quota` | Changes a running container |
| `collector-bad-secret` | Restart with a wrong variable | A shell variable wins over `.env`; the file is never touched |

**Why 100 ms and a tenth of a core?** I tried several values. Half that processor time and no login finished at all: that is an outage, not a slowdown.

**`start_attack`** waits for "attack starts" in the log. Python needs a moment to start, and that is not part of the attack.

## `stack.py`
Small helpers for Docker, HTTP and JSON. **Only the standard library**, so you can run it without installing anything.
- **`ProxyHandler({})`**: ignore proxy settings. All addresses are on this machine.

## `__main__.py`
- **`SIGTERM` becomes `sys.exit`**: Python then runs `finally`. *If removed:* a polite "please stop" from the system would leave the fault in place.
- **Exit code 1** if a fault was not detected, so CI fails.
