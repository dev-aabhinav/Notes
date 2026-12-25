# `tests/integration/test_incidents.py`

Webhook and grouping with a real PostgreSQL. Run it with `pytest -m db`.

- **`server`** is in `conftest.py`, because two test files use it. pytest finds fixtures in a file of that name by itself. It starts a temporary PostgreSQL (`scripts/temporary_postgres.py`), and `scope="session"` means once for all tests.
- **`database`** creates an empty database for every test, so no test depends on another.
- **`monkeypatch.setattr(main, "all_checks", ...)`**: replaces the twenty real questions with two. One answers, one always fails.

The tests to understand first:
- **Eight messages at once open one incident.** Remove the lock and it fails.
- **Returns soon: joins. Returns later: new incident.** The test moves the time in the database and does not wait eleven minutes.
- **A long alert keeps the incident active**, even after two hours.
- **An interrupted investigation is repeated after a restart.**
- **Evidence, then the search**: the incident has three documents and the question that found them (M4, with the simple stand-ins for the models).
- **A repeated alert changes nothing**: the whole incident before and after is compared.
