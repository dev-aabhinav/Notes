# `tests/test_app.py`

The web service without a database.

- **Wrong or missing secret gives 401.** The database address in this test does not exist. If the code touched the database before checking the secret, the test would fail in another way.
- **`TestClient(app)` without `with`**: the start-up code does not run.
- **An empty secret stops the start.**
