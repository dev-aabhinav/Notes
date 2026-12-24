# `tests/test_tools.py`

The tools with small invented answers. No network is used.

- **`httpx.MockTransport`**: a function that plays the server. The client does not notice.
- **The client refuses to write**: PUT, DELETE, PATCH and POST all raise an error.
- **NaN is dropped**, because PostgreSQL cannot store it in JSON.
- **Zeros**: noise for an error, important for "reachable".
- **An admin event does not leak**: the test event contains a secret and an email address, and neither may appear.
- **A source that hangs does not stop the others.** `monkeypatch` shortens the limit to 0.01 s, so the test is fast.
- **All sources down**: there are still twenty pieces of evidence, each with an error.
