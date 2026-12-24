# `simulator/attack.py`

Two attacks on synthetic accounts.

- **`brute_force`**: one address, one account, many passwords.
- **`credential_stuffing`**: many addresses, many accounts, one attempt each. 80% of the names do not exist here, because leaked lists come from other websites.
- **`yield` in an endless loop**: this is a **generator**. It produces one attempt at a time, only when asked, so an endless loop is no problem. Tests take 200 with `islice`.
- **`198.51.100.x`**: a second range reserved for documentation, different from the normal users' range.
- **`except httpx.HTTPError: pass`**: attackers carry on after an error. An empty `except` is usually bad style; here a comment says why it is right.
- **Why not a new container image:** it runs in the simulator's image. Alloy collects only Keycloak and its database, so the attack's own output never reaches the agent.
