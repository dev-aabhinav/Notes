# Walkthrough: `server/include/minidb_server/visitors.h` (M7, ADR 0032)

**Library analogy.** At the entrance each visitor gets a numbered wristband (the token) and a personal
shelf with a random label (the table prefix). Only one clerk serves a visitor at a time. A visitor may
make about 10 requests a second, with short bursts allowed (the token bucket). Every 5 seconds a janitor
walks around: a visitor who started a batch (BEGIN) and walked away a minute ago has it cancelled, and the
shelves of visitors gone for 30 minutes are cleared. When the library reopens after closing, all
personal shelves are cleared: the old wristbands are no longer valid anyway.

```mermaid
stateDiagram-v2
    [*] --> Active: POST /api/session (token, prefix, Session)
    Active --> Active: request (Touch)
    Active --> TxnRolledBack: idle > 60 s with BEGIN open
    TxnRolledBack --> Active: next request
    Active --> Gone: idle > 30 min (sweeper drops its tables)
    Gone --> [*]
```

## Types
- `VisitorLimits` (line 39): every number in one place, defaults for production, overridable by tests
  (a 1-second idle timeout, no background sweeper). `session_rate_window` is the "minute" of the per-address
  limit, shortened in a test.
- `Visitor` (line 56):
  - `mu`: held for a whole request. A second request from the same visitor while one runs gets 409
    instead of waiting (`api.cpp` try-locks it). A `Session` is not thread-safe, and that is fine:
    it is only ever used under this mutex.
  - `session`, `prefix`: public members, because the API uses them directly under `mu`.
  - `TakeToken`, `Touch`, `LastSeen` use a *second*, private mutex `state_mu_`: the sweeper must be
    able to read `LastSeen` while a long request holds `mu`.
- `VisitorManager` (line 74): `by_token_` (token -> visitor), `created_by_ip_` (recent session creations
  per address), the sweeper thread and its stop flag.

## Security notes (why the token is the only credential)
- 128 random bits from the OS: guessing one is hopeless (2^128 tries).
- The token is never logged. The table prefix is random and **unrelated** to the token, so seeing a table
  name (in a log or an error) gives no access.
- Nothing is stored on disk about visitors, so there is nothing to leak and nothing to clean up after a
  crash, except their tables, which the next start drops.

## C++ features first used here
- **`std::shared_ptr<Visitor>`**: a pointer with a reference count; the object is freed when the last
  `shared_ptr` to it goes away. `Find` returns one, so a request keeps its visitor alive even if the
  sweeper removes it from the map at that moment. With `unique_ptr` in the map, the sweeper's erase would
  free a visitor that a running request is still using.
- **`std::map<K, std::deque<time_point>>`**: per-address queue of recent creation times (oldest at the
  front). This is a *sliding window* rate limit.
