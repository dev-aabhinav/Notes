# `deploy/prometheus/rules/alerts.yml`

Six alerts on symptoms (ADR 0020). This page also explains PromQL, the query language of Prometheus.

## PromQL in five minutes
- **Selector:** `up{job="keycloak"}` is every series named `up` with that label. `=~` matches a pattern, `!=` means "is not".
- **Counter:** a number that only goes up, such as total requests. The number itself is not interesting; how fast it grows is.
- **`rate(x[1m])`**: average growth per second over the last minute. It copes with restarts, when a counter falls back to 0. *If you left it out,* you would compare totals since the start, and an outage after a good week would hardly move the ratio.
- **`sum by (le) (...)`**: add series together but keep the label `le` separate.
- **Gauge:** a number that goes up and down, such as connections in use. Read it directly, without `rate`.

## Parts of every rule
- **`expr`**: the condition. The alert is active for every series the expression returns.
- **`for: 30s`**: it must stay true for 30 seconds. Until then the alert is *pending*, then *firing*. *If removed,* one bad scrape would call someone out.
- **`labels`**: `system: login` is on all rules, and Alertmanager groups by it.
- **`annotations`**: text for people. `{{ $value }}` is the measured number.

## The rules
- **`TargetDown`**: `up == 0`. Prometheus creates `up` itself on every scrape.
- **`HighErrorRate`**: failed requests divided by all requests, above 5%.
  - `status=~"5..|RESET"`: status codes from 500 to 599, **or** requests that the user gave up on (`RESET`). The second part was added in M2. With the network cut, Keycloak never answered, so there were no 5xx at all, and an alert on errors stayed silent while nobody could log in. A wrong password gives 400. *If 4xx counted too,* an attack or a few typos would look like a broken server.
  - `uri=~"/realms/.*"`: only real login traffic. *If removed,* Keycloak's own health check, which answers 503 while starting, would count as user errors.
- **`HighLatency`**: p95 above 1 second.
  - A **histogram** counts requests in buckets: up to 0.5 s, up to 1 s and so on. `le` means "less than or equal".
  - `histogram_quantile(0.95, ...)` finds the bucket in which the 95th percentile falls and estimates a value inside it. It is an estimate, not an exact number.
  - *Why p95 and not the average:* if 90 people wait 0.05 s and 10 wait 5 s, the average is about 0.5 s and looks fine. p95 shows the 5 s.
- **`DatabasePoolSaturated`**: 18 of 20 connections in use. Keycloak does not export the limit, so the number is written here, and a test compares it with `docker-compose.yml`.
- **`FailedLoginSpike`**: more than 0.5 failed logins per second. `error!=""` selects failures, because the label is empty on success.

- **`LogVolumeHigh`** (added in M2): more than 20 log lines per second from one service. Alloy counts the lines, because Loki itself does not tell Prometheus.

## A remaining blind spot
If every thread is busy, Keycloak cannot serve `/metrics` either. Then only `TargetDown` is left, which says that something is wrong, but not what.
