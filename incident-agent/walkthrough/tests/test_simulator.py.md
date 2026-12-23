# `tests/test_simulator.py`

Tests the simulator without Keycloak and without waiting.

- **`FakeKeycloak`** with **`httpx.MockTransport`**: httpx passes each request to our function and not to the network. The code under test does not notice.
- It answers a wrong password with **400**. The real Keycloak does that too; I looked before writing the fake. A fake built on an assumption proves nothing.
- **`CAREFUL` and `CLUMSY`**: typo rates of 0 and 1, so there is no chance involved.
- **`no_sleep`**: replaces the waiting.
- **`play`**: `asyncio.run` runs async code from a normal function.

## The most valuable test
`test_slow_answers_do_not_reduce_the_traffic` uses a server that never answers. After 0.2 seconds, more than ten visits must be waiting at the same time. If someone changes `create_task` to `await`, only one is waiting, and the test fails.
