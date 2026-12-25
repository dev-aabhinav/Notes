# `chaos/catalogue.py`

The training exercises of the emergency ward. For each one, an actor knows the illness, and the answer is in a sealed envelope.

## `Fault`
- **`true_cause`**: the sealed envelope, in one sentence.
- **`expected_alerts`**: alerts that must fire. A `frozenset` is a set that cannot be changed.
- **`inject` and `revert`**: functions stored as values. `Callable[[], None]` means "a function that takes nothing and returns nothing". We pass `stop_database`, not `stop_database()`; the brackets would run it immediately.
- **`has_runbook=False`**: the agent will find no instructions for this one.

**Every `revert` can be called at any time**, even if the fault is not active. This is called **idempotent**. `chaos reset` relies on it.

## The faults, one by one
| Fault | What happens | What gives it away |
|---|---|---|
| `database_down` | Database container stopped | `pg_up` is 0, errors 500 |
| `database_slow` | 120 ms added to each answer | Slow, but no errors, and the pool is partly used |
| `network_partition` | Data is swallowed silently | Every connection in use and none can be opened, **but** the exporter still reaches the database |
| `pool_exhausted` | A forgotten transaction locks a table | Pool full **and** an exclusive lock in the database |
| `keycloak_crash` | Process killed | Target down, no log line at the end |
| `keycloak_memory` | Restarted with a limit that is too low | Many restarts, "Killed" in the log |
| `brute_force` | Many passwords, one account | One user name, one address |
| `credential_stuffing` | Leaked list | Many names, many addresses, most users unknown |
| `client_secret_rotated` | Secret changed | `invalid_client_credentials`, one admin event |
| `required_action_added` | All users must change password | `resolve_required_actions`, fifty admin events |
| `database_log_flood` | Every query is logged | Log volume |
| `keycloak_cpu` | CPU limit too low | Slow while the database is fine, throttling |

## Lines worth explaining
- **`CATALOGUE_VERSION`**: 2, because two faults changed after the first run. Results with different versions must not be mixed.
- **`expected_alerts` of `network_partition`**: only `HighErrorRate`. The pool alert fires only if the pool had already grown to 18 connections before the cut. Something that depends on luck cannot be a "must".
- **`"--cpus", "0.12"`**: found by trying. At 0.15 latency was right at the alert limit; at 0.10 many logins failed, so it looked like another fault. This depends on the computer.
- **`docker("compose", "kill", ...)`**: SIGKILL cannot be caught, so Keycloak logs nothing. A real crash often looks like that.
- **`_restart_keycloak_with_memory`**: the limit is changed while the container is stopped. Lowering it on a running container failed on my machine: "unable to set memory limit".
- **`--memory-swap` equal to `--memory`**: no swap. *Without it,* the container could move memory to disk and become slow instead of being killed.
- **`restore_cpu`**: `docker update --cpus 0` sounds like "no limit". Docker accepts it and keeps the old limit. *If I had trusted it,* Keycloak would have stayed throttled in every later test.
- **`{"timeout": 0}`**: swallow data for ever without closing the connection. A closed connection gives an error at once; a broken network gives silence, and that is much harder on a program.
- **`LOCK TABLE ... IN EXCLUSIVE MODE`**: blocks writing and allows reading. A stronger lock also blocked the metrics exporter, so the evidence disappeared together with the service.
- **`pid <> pg_backend_pid()`**: do not end our own connection. *Without it,* the query could find itself, because its text contains the words it searches for.
- **`*["compose", ...]`**: the star unpacks a list into separate arguments. It only serves to group long commands.
