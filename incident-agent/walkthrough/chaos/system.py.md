# `chaos/system.py`

The tools the faults use: Docker, Toxiproxy and Keycloak's admin API.

- **`docker(*args)`**: runs a Docker command from the repo folder. `subprocess.run` with a **list** does not start a shell, so special characters in an argument are harmless.
- **`raise RuntimeError(... stderr ...)`**: Python's own error only says "exit status 1". Docker's message says why.
- **`ps --all`**: also finds stopped containers. *Without it,* we could not restart Keycloak after a crash.
- **`start_and_wait`**: `--no-recreate` keeps the same container. `--wait` returns only when it is healthy.
- **`"stream": "downstream"`**: the direction from the database to Keycloak.
- **`raise_for_status()`**: httpx does not treat a 404 or 500 as an error by itself. *Without this,* a fault could fail to start and we would record a run without a fault.

## `Admin`
Uses the same API as the admin console, so Keycloak records an **admin event**. *If we changed the database directly,* there would be no trace, and the agent could not find the cause.

- It logs in and sends the token in the `Authorization` header.
- **`if client["secret"] != secret`**: only send real changes. The first version wrote to all fifty users on every reset and left fifty admin events. Those would have been false evidence in the next incident.
