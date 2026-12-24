# `scripts/check_config.sh`

Lets each tool check its own configuration, before anything is started. It needs Docker but not the running system. In CI it runs beside the Python checks, at the same time.

- **`image()`** reads the version from `docker-compose.yml`. *If the version were written here again,* we could check with one version and run another.
- **`run --rm`**: delete the container afterwards.
- **`promtool check config`**, **`amtool`**, **`loki -verify-config`**, **`alloy validate`**: is the file valid?
- **`promtool test rules`**: do the alerts behave correctly? A rule can be perfectly valid and never fire.
- **`mktemp` and `trap ... EXIT`**: create a temporary `.env` and delete it at the end, even if a check fails.
- **`docker compose config --quiet`**: is the Compose file valid?
