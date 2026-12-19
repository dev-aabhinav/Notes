# `simulator/runner.py`

## What this file is for
Executes a plan on schedule: waits until each action is due and hands it to a
pool of worker threads. Counts outcomes (`login_ok`, `login_failed`,
`refresh`, `admin_update_user`, `error`...).

**Analogy.** The drill coordinator with a stopwatch and eight volunteers:
at each scripted time, the next free volunteer acts out the next line. A
volunteer who trips doesn't stop the drill; the coordinator notes it.

```mermaid
sequenceDiagram
    participant R as Runner (main thread)
    participant W as Worker thread
    participant KC as Keycloak
    R->>R: sleep until action.at
    R->>W: submit Visit
    W->>KC: password grant (wrong password)
    KC-->>W: 401, records LOGIN_ERROR
    W->>KC: password grant (right password)
    KC-->>W: tokens, records LOGIN
    W->>KC: refresh grant
    KC-->>W: new tokens, records REFRESH_TOKEN
    W->>KC: logout
    KC-->>W: 204, records LOGOUT
    W-->>R: Counter(login_failed=1, login_ok=1, refresh=1, logout=1)
```

## Concepts
- **`Protocol` (structural typing)**: `Api` lists the methods the runner needs.
  Any object with those methods satisfies it: no inheritance required.
  `KeycloakApi` does; so does the test's `FakeApi`. mypy checks both. This is how
  the runner is tested without a server.
- **Thread pool** (`ThreadPoolExecutor`): a fixed set of threads that run
  submitted functions. `submit` returns a **Future**: a placeholder for a result
  that will exist later; `future.result()` waits for it and re-raises any
  exception the function raised.
- **`Counter`**: a dict that counts; `+=` adds counts.
- **Injected time** (`sleep`, `clock` parameters): tests pass a no-op sleep and
  a frozen clock, so a 10-minute plan runs instantly.

## Block by block
- **`Runner.__init__`**: dependencies and settings. `step_pause_s=0.3` spaces the
  steps inside a visit, like a person would.
- **`run`**:
  - Sorts by `at`, computes `delay = start + action.at - clock()`, sleeps if
    positive. If the runner is behind schedule (delay negative), it submits
    immediately rather than "catching up" by skipping.
  - After submitting everything, collects results in order. A failed action's
    exception is caught, counted as `error` and logged, and the run continues:
    one Keycloak hiccup shouldn't end a multi-hour simulation.
- **`_execute`**: dispatch on type with `isinstance`. Each action returns its
  **own** `Counter`, merged by the main thread. Threads never update shared
  state, so no locks are needed and no race conditions are possible.
- **`_visit`**: the sequence in the diagram. Note `login_rejected`: the *right*
  password refused, which happens when an admin action disabled the user
  earlier. That interaction between scenarios produces realistic
  `LOGIN_ERROR user_disabled` events.
- **`_admin`**: `create_user` (409 → skipped). Other kinds look up the user's
  ID first; if missing (e.g. targeted before being created) → `admin_skipped`,
  not an error. `update_user` sends the **full** profile (first, last, email),
  because Keycloak's user-profile validation can reject an update that omits
  required fields. The `assert a.role is not None` documents an invariant the
  planner guarantees and lets mypy know the type is `str`.
- **`seed_residents`**: `sum(...)` of booleans counts how many were created;
  idempotent thanks to the 409 handling.

## Edge cases and tests
| Case | Test |
|---|---|
| Typos, success, refreshes, logout; exact call order | `test_visit_with_typo_refreshes_and_logout` |
| Disabled user rejected even with the right password | `test_disabled_user_is_rejected_even_with_the_right_password` |
| Admin action on a missing user is skipped | `test_admin_action_on_missing_user_is_skipped_not_failed` |
| One action raises, the run continues and logs it | `test_a_failing_action_is_counted_and_the_run_continues` |
| Runner sleeps until each action is due | `test_runner_waits_until_each_action_is_due` |
| Seeding twice creates users once | `test_seeding_twice_creates_users_once` |

## What would break if we removed...
- **The `try/except` around `future.result()`**: one failed request ends the
  whole simulation with a traceback.
- **Per-action Counters** (using one shared Counter instead): concurrent `+=`
  from 8 threads could lose increments; counts would be wrong.
