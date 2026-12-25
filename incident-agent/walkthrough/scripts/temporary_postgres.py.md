# `scripts/temporary_postgres.py`

An empty PostgreSQL that disappears afterwards. The database tests and the search measurement use it, so neither touches your real incidents.

- **`@contextmanager`** makes a function usable with `with`. Everything before `yield` is the preparation, everything after it the cleaning up. **`finally`** makes sure that the container is stopped, also after an error.
- **Port 0**: Docker picks a free port, so two test runs can happen at the same time.
- **The loop**: the container runs at once, but PostgreSQL needs a moment before it accepts connections.
- **`IMAGE`** must be the same version as in `docker-compose.yml`. A test compares them.
