# `deploy/observability/grafana/provisioning/datasources/datasources.yml`

## What this file is for (plain English first)
Tells Grafana at start-up **where the gauges and the job sheets are
kept**: Prometheus for metrics, Jaeger for traces. No clicking through
settings, and the dashboard can name them by a fixed `uid`.

## Concepts introduced here
- **Provisioning**: configuration as files, read at start; the setup is in
  git and identical on every machine (infrastructure as code).
- **`access: proxy`**: Grafana's server talks to the data source (inside
  the Docker network, `http://prometheus:9090`), not the browser.

## Block by block
- `Prometheus` (uid `prometheus`, default), `Jaeger` (uid `jaeger`).

## What would break if removed
The dashboard's panels would show "data source not found".
