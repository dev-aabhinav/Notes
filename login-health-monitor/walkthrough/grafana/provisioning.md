# `grafana/provisioning/`

Grafana reads this folder at startup, so nobody has to click anything. **Hostel:** the wall of screens hangs correctly before the first guard arrives.

## `datasources/datasources.yml`: where the numbers come from
- **`uid: prometheus`**: a fixed ID. *If removed:* Grafana invents one, and every panel, which refers to this ID, says "data source not found".
- **`timeInterval: 15s`**: as often as Prometheus reads. Grafana uses it to choose a sensible step for charts.
- **`user: grafana`**: may only read. A dashboard query that tries to delete something fails.
- **`secureJsonData`** and `$GRAFANA_DB_PASSWORD`: Grafana stores the password encrypted, and it comes from `.env`, never from git.
- **`sslmode: disable`**: no encryption between two containers on one machine. Across a real network this would be wrong.

## `dashboards/dashboards.yml`: which dashboards to load
- **`path: /dashboards`**: the folder of generated JSON files.
- **`allowUiUpdates: false`**: nobody can save changes in the browser. *If true:* the screen and the files in git would slowly drift apart.
