# `scripts/reconcile.sh` and `scripts/smoke_test.sh`

## `reconcile.sh`
Compares our totals with Keycloak's own database. **Hostel:** at the end of the day, the clerk's tally must equal the gate register.

1. **Stop the simulator**, so the numbers stand still.
2. **Wait** until both streams have been read past that moment. It checks `read_until` instead of sleeping for a fixed time: no longer than necessary, and never too short.
3. **Compare** both sides as sorted text.
4. **`trap ... EXIT`** restarts the simulator whatever happens.

- It reads Keycloak's tables directly. The collector must not do that (ADR 0006), but here it is an advantage: an **independent** source would reveal a bug in our API reading.
- An empty result is a failure. Otherwise "nothing equals nothing" would pass.
- *Limit:* it compares totals per type and result, not per user or bucket.

I proved that it can fail by adding 1 to one count: it reported `LOGOUT 547` against `548`.

## `smoke_test.sh`
Waits for the first logins, **kills** the collector for 10 seconds during traffic, starts it again, then reconciles. `kill` gives no chance to tidy up, like a real crash.

## In `check.sh`
- `-p 127.0.0.1::5432` lets Docker choose a free port, so it never clashes.
- `pg_isready -h 127.0.0.1` asks over TCP. During first setup PostgreSQL answers only on a local socket, so asking there would say "ready" too early.
