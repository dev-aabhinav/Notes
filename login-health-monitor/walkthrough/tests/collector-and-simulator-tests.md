# M1 tests

| File | What it proves |
|---|---|
| `test_collector_events.py` | Events are converted, hashed and bucketed correctly |
| `test_collector_keycloak.py` | Every page is read, and server errors are not hidden |
| `test_collector_store.py` | Counting is exact, on a real PostgreSQL |
| `test_simulator.py` | The traffic pattern, the random arrivals and the fake people |

## Techniques worth explaining
- **Fake server inside the test:** `httpx.MockTransport` answers requests from a Python function. No network, so it is quick and repeatable.
- **Boundary cases:** with a page size of 3, we test 0, 1, 3, 4 and 7 events. Off-by-one bugs live at 3 and 4.
- **`monkeypatch`** changes `PAGE_SIZE` for one test and restores it afterwards.
- **A real database for database code:** a fake one would not have `ON CONFLICT` or transactions, which are exactly what we need to test. `check.sh` starts a temporary one. Without it, these tests are skipped with a message.
- **`test_a_failure_halfway_saves_nothing`:** adds a rule that makes the *last* step fail, then checks that the earlier steps were undone. It proves the transaction works.
- **Fixed seed** in the Poisson test: the result is random-looking but the same every run.
