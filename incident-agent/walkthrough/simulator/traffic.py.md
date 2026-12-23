# `simulator/traffic.py`

## `visit`
One person's visit: maybe a typo, log in, wait, refresh, log out.

- **`rng.random() < person.typo_rate`**: true in that share of cases.
- **It returns a text** such as `"ok"` or `"login returned 500"`. The caller decides what to do with it, and tests can compare it.
- **`except httpx.HTTPError`**: covers refused connections and timeouts. *If removed,* an error during an outage would end that visit with an ugly trace. More important: we expect these errors, so they are part of the result and not a crash.
- **It stops at the first failure**, like a person who sees an error page.
- **`sleep` is a parameter**: tests pass one that does not wait, so they finish in milliseconds.

## `run_forever`
Starts new visits at random moments.

- **`rng.expovariate(visits_per_second)`**: the gap until the next visit. With 2 per second the average is half a second, but the gaps vary, as with real independent people. This is called a **Poisson process**.
- **`asyncio.create_task(...)`**: start the visit and carry on **without waiting**. *This is the most important line.* If we used `await visit(...)`, a slow Keycloak would get fewer visitors, and the outage would look smaller. That mistake has a name: **coordinated omission**.
- **`visits.add(task)`**: Python may delete a running task that nobody holds on to. *If removed,* some visits could vanish halfway through, at random.
- **`add_done_callback(visits.discard)`**: forget it when it is finished. *If removed,* the set would grow for ever, which is a memory leak.
- **`visit_and_log`**: writes a line only when something goes wrong.
