# `scripts/check_dashboards.py`

## What this file is for
Runs every query of every dashboard and fails if one returns nothing. **Why:** a misspelled metric is not an error in Prometheus. The panel is empty, and an empty panel looks calm.

## Block by block
- **Standard library only**, so CI can run it without installing anything.
- **`MAY_BE_EMPTY`**: the 5xx line should be empty while nothing is broken. An explicit exception is better than a weaker check.
- **`call`**: adds the Grafana login, and ignores proxy settings because everything is local.
- **`has_data`**: `NaN` does not count as data. SQL queries go through Grafana, so its database login is tested too.
- **`main`**: checks that Grafana loaded all panels, then retries for up to 90 seconds, because `rate()` needs a few reads first. It stops as soon as everything has data.
- **`up == 0`**: also fails if any target is down.

On its first run it reported that the collector could not be read. The dashboards would have shown that only to someone who was looking.

## Added in M4
**`--anomalies`** checks only the Anomalies dashboard. It needs history and a real finding, which only `anomaly_test.sh` prepares. A normal run says that it left this dashboard out.

## Added in M8
**`cause_one_refused_request`**: asks for a realm that does not exist, so Keycloak answers 404.
- The 4xx panel needs at least one refused request. Before, the check hoped that a mobile user mistypes in time. On a Saturday nobody did, and the build failed although nothing was broken.
- Why this request? It creates no login event, so the comparison of totals in `smoke_test.sh` is not disturbed.
- Why not add the query to `MAY_BE_EMPTY`? Then a misspelled metric name in that panel would no longer be noticed.
