# `deploy/observability/prometheus.yml`

## What this file is for (plain English first)
The **inspector's round**: which rooms to visit (targets) and how often
(every 15 s). Prometheus reads it at start-up.

```mermaid
flowchart LR
    P[Prometheus container] -- "every 15 s" --> A["host.docker.internal:9464<br/>API /metrics"]
    P -- "every 15 s" --> W["host.docker.internal:9465<br/>worker /metrics"]
    P --> S["localhost:9090<br/>itself"]
```

## Concepts introduced here
- **Scrape config / job / target**: a job is a named group of targets;
  every series gets `job` and `instance` labels.
- **`up` metric**: Prometheus records `up{job=...}` = 1 or 0 for every
  scrape, so "the worker is down" is a query, not a guess.
- **`host.docker.internal`**: the name a container uses for the machine it
  runs on (needs `host-gateway` on Linux; see the compose file), because
  the API and worker run on the host with `go run`.
- **Evaluation interval**: how often recording/alert rules would run (none
  yet; alerts come with a hosted setup in M11).

## Block by block
- `global`: 15 s scrape and evaluation.
- Jobs `api` (:9464), `worker` (:9465, with a note that a second local
  worker needs its own port and line), `prometheus` (self).

## What would break if removed
Prometheus would not start (the compose file mounts this path).
