# `deploy/grafana/provisioning/datasources/warehouse.yaml`

## What this file is for
It tells Grafana, at startup, to create the PostgreSQL data source
**Warehouse**. Nobody has to click through "Add data source" after
`docker compose up`.

**Plain English.** The notice board's standing permission slip: "you may
read the register in room `warehouse-db`, as `dashboard_reader`". The
password isn't written on the slip; it is handed over at the door (an
environment variable).

## Concepts (first time they appear)
- **Grafana provisioning.** Grafana reads YAML files in
  `/etc/grafana/provisioning/` at startup and creates data sources,
  dashboards and so on from them. This is configuration as code: reviewed in
  git, identical on every machine.
- **Data source.** Grafana's connection to a database. Panels run their
  queries through it.
- **`${VAR}` expansion.** Grafana replaces `${VAR}` in provisioning files
  with the environment variable's value.
- **`secureJsonData`.** Fields Grafana stores encrypted and never sends back
  to the browser.

## Block by block
- `apiVersion: 1` is the provisioning file format.
- `uid: warehouse` is a **fixed id**. The dashboard JSON refers to its data
  source by this uid, so the two files always match. Without it, Grafana
  would generate a random uid and the dashboard couldn't find its data
  source.
- `type: grafana-postgresql-datasource` is the built-in PostgreSQL plugin's
  current id.
- `access: proxy`: the Grafana server connects to the database, not the
  browser. The database is never exposed to the browser.
- `url: warehouse-db:5432` is the Compose service name on the internal
  network.
- `user: dashboard_reader` is **the read-only role**, never the pipeline's
  own login. A leaked dashboard password can only read the allowed tables.
- `editable: false`: the UI can't change it; the file is the truth.
- `jsonData`:
  - `database: ${WAREHOUSE_DB}`;
  - `sslmode: disable`: the connection is a container-to-container hop on
    one host. Over a real network this would be `require` or stricter;
  - `maxOpenConns: 5` caps connections so a busy dashboard can't exhaust
    the database.
- `secureJsonData.password: ${DASHBOARD_DB_PASSWORD}` comes from `.env`
  through Compose. The same value is set on the role by `pipeline migrate`.

## Edge cases and the tests that cover them
| Case | Test |
|---|---|
| Uses uid `warehouse` and user `dashboard_reader` | `tests/unit/test_dashboard_json.py::test_every_query_uses_the_provisioned_data_source` |
| Password only from the environment | `test_no_secret_in_the_provisioning_files` |
| Live: Grafana healthy; every panel loads | `bench/results/2026-12-23-m7-summaries/` (`/api/health`, screenshot) |

## What would break if removed
- **The fixed uid.** Every panel shows "data source not found".
- **The environment variable for the password.** The secret would end up in
  git.
