# `keycloak-db/monitoring-user.sh` and `events-db/reader-user.sh`

Scripts in `/docker-entrypoint-initdb.d/` run **once**, when the database is created. To run them again you must delete the volume (`docker compose down -v`).

**`monitoring-user.sh`**
- `pg_stat_statements`: an extension that counts and times every kind of query. It must also be loaded at startup (`shared_preload_libraries` in the Compose file).
- `GRANT pg_monitor`: a built-in role that reads statistics but not tables. If this login leaked, no user data would.

**`reader-user.sh`**
- `ALTER DEFAULT PRIVILEGES`: the collector creates its tables *later*. An ordinary `GRANT` covers only tables that exist now.

**`:'password'`**: psql puts the value in quotes safely, so a quote inside the password cannot break the command. The `'SQL'` in quotes stops bash from touching the text.
