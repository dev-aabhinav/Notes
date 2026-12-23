# `deploy/postgres/create-metrics-user.sh`

Creates the database account that the metrics exporter uses.

- **Why a second account:** the `keycloak` user can read and delete everything. The exporter only needs statistics. If it were ever broken into, `pg_monitor` gives no access to Keycloak's tables. This is **least privilege**.
- **When it runs:** PostgreSQL's image runs everything in `/docker-entrypoint-initdb.d/` when the data folder is empty, so only once. That is why a changed password needs `docker compose down -v`.
- **`set -euo pipefail`**: stop at the first error.
- **`ON_ERROR_STOP=1`**: *without it,* `psql` prints an error, carries on and reports success.
- **`:'password'`**: `psql` puts the value in quotes and escapes it. *If the shell pasted it into the SQL,* a password with a `'` in it would break the command. That is how SQL injection works.
- **`<<'SQL'`**: feeds the lines to `psql`. The quotes around `SQL` stop the shell from changing anything in them. It has to come this way, because `psql -c` does not replace `:'password'`.
