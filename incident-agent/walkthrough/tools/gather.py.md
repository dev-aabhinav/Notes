# `tools/gather.py`

Several nurses work at the same time.

- **`asyncio.gather(*...)`**: starts all twenty checks and waits for all of them. One after another, a slow source would add up. The answers come back in the order of the questions, whichever finished first, so E8 is always the same question.
- **`asyncio.timeout(10)`**: after ten seconds, the check is cancelled. *Without it,* a Keycloak that accepts the connection and never answers could hold up the diagnosis.
- **`except (...)`**: a failed source becomes evidence with an `error`. "Keycloak does not answer" is a finding.
- **Why not `except Exception`?** A bug in our own code should not look like "source not available". The list contains only what can go wrong with other systems: network, timeout, or an answer in an unexpected form.
- **`[:300]`**: error messages can be long.
