# `tools/prometheus.py`

Fourteen questions about numbers. Vital signs.

## The list `METRICS`
Each entry has a title and a PromQL query. Learn these three groups:

**What users notice:** requests by status, latency (p95), failed logins by error.

**What is reachable:** `up` (can Prometheus read the metrics page?) and `pg_up` (can the exporter reach the database?). The exporter does not use Keycloak's network path. *That is how a cut network is told apart from a stopped database.*

**What is used up:** database connections, waiting requests, locks, long transactions, CPU, memory, log lines.

Some PromQL:
- **`sum by (status) (...)`**: add up everything, but keep one line for each status.
- **`max(...)`**: the largest value. For "longest transaction", the sum would make no sense.
- **`throttled_periods / periods`**: Linux gives a container CPU time in slices of 0.1 seconds. This is the share of slices in which it had to stop and wait.
- **`/ 1024^2`**: bytes to MiB. 658505728 is hard to read, 628 is not.

## `describe`
Turns about 60 numbers into one line: `usually 0, latest 55, lowest 0, highest 55 at 07:46:20`.

- **`median`** is the middle value. A fault is a minute or two old when the alert fires, so most of the fifteen minutes were normal, and the median shows "normal". *An average* would be pulled up by the fault.
- **The time of the highest value.** The first version left it out. I tried it on old data, and the peak of an earlier incident looked like part of the current one.
- **"no data for the last 60 s"**: when Keycloak dies, its metrics stop. The latest value would still say that everything is fine.

## `metric`
- It is a function that builds and returns another function, `run`. `run` remembers `title` and `promql`. This is called a **closure**.
- **`query_range`**: values over a period. (`query` gives one moment.)
- **`math.isfinite`**: 0 divided by 0 gives NaN, "not a number". PostgreSQL refuses to store it in JSON. *Without this line,* saving the evidence would fail exactly when Keycloak gets no requests.
- **`unused`**: Keycloak reports every error it has ever seen, also with the value 0. Those lines are dropped. A zero in `up` means "dead", so it must stay.
- **`MAX_SERIES`**: a cap, so that one query cannot return thousands of lines.
