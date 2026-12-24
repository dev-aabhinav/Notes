# `tests/integration/test_stack.py`

Tests the running system. Start it, then `pytest -m stack`. A normal `pytest` skips these, because `pyproject.toml` sets `addopts = "-m 'not stack'"`.

- **`wait_for`**: checks every two seconds for up to a minute. Right after the start there are no numbers yet. *With a fixed `sleep(60)`* the tests would always be slow; *without waiting* they would sometimes fail.
- **`query`** returns a small dictionary such as `{"keycloak": 1.0}`, which makes the tests readable.

## What each test protects
- **Targets**: Prometheus reaches everything, and the exporter reaches the database.
- **Container metrics**: exactly the two watched services are there. This would have caught cAdvisor being "healthy" with no data.
- **Logins**: successful logins are counted and p95 can be calculated.
- **No alert in normal traffic**: also checks that five rules are loaded. *Without that,* the test would pass if the rules were missing altogether.
- **Loki**: only the two services, and the log level was recognised.
- **No tool names in the logs**: searches for "toxi", "simulator" and "chaos". This protects the honesty of the evaluation.
- **Different addresses**: asks Keycloak's database directly whether `X-Forwarded-For` works.
