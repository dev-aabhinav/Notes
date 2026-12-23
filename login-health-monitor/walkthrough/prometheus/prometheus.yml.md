# `prometheus/prometheus.yml`

## What this file is for
Tells Prometheus what to read, how often, and which rules to check. **Hostel:** the guard's duty sheet, listing which meters to read and how often.

In M0 the only target is Prometheus itself. Real targets arrive in M2.

## Block by block

**`scrape_interval: 15s`**: every 15 seconds Prometheus sends an HTTP GET to each target's `/metrics` page and stores the numbers.
- Shorter gives faster detection but more storage and load. Longer can miss short spikes.
- *If removed:* the default of 1 minute applies, and detection becomes slower without any error message.

**`evaluation_interval: 15s`**: how often alert rules are checked.
- It matches the scrape interval. Checking more often would mostly re-read the same data.
- *If removed:* also 1 minute by default.

**`rule_files: - rules/*.yml`**: loads every rule file in that folder. The path is relative to this config file.
- *If removed:* Prometheus runs happily with **no alerts at all**. This is a silent failure, which is why the check script prints how many rule files were found.

**`scrape_configs`**: the list of targets.
- `job_name: prometheus` becomes the label `job="prometheus"` on every series.
- `targets: ["localhost:9090"]` becomes the label `instance`. The path `/metrics` is assumed.
- `static_configs` means a fixed list. Large systems use service discovery instead, because targets come and go.

## Added in M2

**Seven jobs.** Host names such as `keycloak` are service names in Docker Compose.

**`keycloak:9000`** is the management port. It is not published outside Docker, because metrics can reveal internals.

**`metric_relabel_configs`** edits samples *after* reading and *before* storing.
- **`action: drop` / `keep`**: throw away or keep by name. cAdvisor offered 1,240 samples per read and we store 50.
- **`target_label: service`**: turns `login-health-monitor-keycloak-1` into `keycloak`. `(.+)` captures the middle part.
- **`labeldrop: id|image|name`**: a recreated container gets a new ID. If the ID stayed a label, every restart would start new series. This is **churn**, a common cause of memory trouble.

*Do not confuse it with `relabel_configs`*, which runs *before* reading and decides which targets to read.

## Added in M3
**`alerting:`** tells Prometheus where Alertmanager is. *If removed:* alerts still fire and show on the Prometheus page, but nobody is told. Alertmanager and the receiver are also scraped, so `TargetDown` covers them.
