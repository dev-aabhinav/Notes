# `deploy/prometheus/prometheus.yml`

Prometheus visits each target at regular intervals and stores the numbers it finds. This is called **scraping**. The nurse walks round the ward and writes down every reading.

- **`scrape_interval: 10s`**: how often. *Longer* would miss short problems and delay alerts. *Shorter* costs more memory.
- **`scrape_timeout: 5s`**: give up after five seconds and record `up = 0`.
- **`evaluation_interval: 10s`**: how often the alert rules are checked.
- **`rule_files`**: where the alert rules are.
- **`alerting`**: where to send alerts that fire.
- **`job_name`** becomes the label `job` on every number from that target.
- **`keycloak:9000`**: Keycloak keeps metrics and health on a separate management port, so they are not exposed with the login pages.

- **`job_name: logs`** (added in M2): Alloy's own metrics, which include the number of log lines.
- **Toxiproxy is missing on purpose** (ADR 0019).

## `metric_relabel_configs`
Rules applied to each number after a scrape and before it is stored.
1. **`action: keep`**: throw away containers other than `keycloak` and `keycloak-db`. *If removed,* the agent could see the simulator and the fault proxy (ADR 0019).
2. **`target_label: service`**: copy the long Docker label into a short one. The logs use the same name, so metrics and logs can be matched.
3. **`action: labeldrop`**: remove the long original.

*The order matters:* dropping the label first would leave nothing to copy.
