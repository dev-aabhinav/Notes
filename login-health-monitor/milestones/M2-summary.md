# M2 summary: metrics and dashboards

Date: 2026-12-23

## What was built
- **Prometheus** reading seven targets every 15 seconds.
- **Recording rules** for success rate, error rate and login-time percentiles, with tests.
- **Three Grafana dashboards**, loaded from files: Login health, Dependencies, Monitoring health.
- **Metrics in our own collector.**
- **A check that runs every dashboard query** against the live stack, also in CI.

The Anomalies dashboard and the anomaly job's status come in M4, when there is something to show.

```mermaid
flowchart LR
    K["Keycloak"] --> P["Prometheus<br/>every 15 s"]
    C["Collector"] --> P
    X["postgres_exporter, node exporter, cAdvisor"] --> P
    P --> R["Recording rules"] --> P
    P --> G["Grafana"]
    E[("Events database")] --> G
```

## Key decisions
| Decision | What we gain | What we give up |
|---|---|---|
| Login time = the login form request | Measures the password check | Ignores the time to load the page |
| Own bucket limits | Few series, detail where it matters | Less exact far from the typical range |
| 15 s reads, 5 min window | Steady lines at low cost | Sudden changes appear as slopes |
| Dashboards from Python | Short, consistent, reviewable | No editing in the browser |
| Pool fixed at 20, memory at 2 GB | "Nearly full" has a meaning | Values must be reviewed for real load |

## What we found by testing
- cAdvisor needed containerd's socket.
- Keycloak's session cache metric equalled the count in its database (17 and 17).
- "Connections in use" is normally 0, because queries take microseconds and we look every 15 seconds. It rises when connections are held for long.
- Looking at screenshots revealed problems no test would: overlapping lines, and "no data" in green.

## How to run and test
```bash
docker compose up -d --build --wait
```
```bash
./scripts/check_dashboards.py
```
If you ran M1 before, first delete the old data with `docker compose down -v`: the new database logins are created only in an empty database.

Numbers seen on the dashboards during development are not measurements. Those come in M6 and M7.

## 10 interview questions

**1. Why `rate()` and not the counter itself?**
A counter is a total since the process started. `rate` turns it into "how fast right now", and copes with restarts.

**2. Why p95 instead of the average?**
An average hides a slow minority. If 90 of 100 logins take under 0.1 s and 10 take up to a second, the average can be 0.12 s while p95 is 0.75 s. Those ten people are having a bad time.

**3. How does Prometheus compute a percentile?**
From histogram buckets. It finds the bucket containing the 95th percentile and assumes an even spread inside it. So it is an estimate, and only as good as the bucket limits.

**4. Can you average p95 across servers?**
No. Add up the buckets of all servers, then compute one percentile.

**5. What is a recording rule for?**
It saves a query's result as a metric: faster dashboards, and one definition shared by dashboards and alerts.

**6. What happens to your success rate when nobody logs in?**
There is no value. 0% would raise a false alarm, and 100% would hide an outage. A separate check must catch "no logins at all".

**7. How do you control cardinality?**
No user, IP or container ID in labels; metrics we do not use are dropped while reading; and the number of active series is on a dashboard.

**8. Logins are slow. How do you find out why?**
On Dependencies: are requests waiting for a connection? Is query time up? If connections in use climb but query time is flat, the delay is between Keycloak and the database. Then GC pauses and CPU.

**9. Who watches the monitoring?**
The Monitoring health dashboard: every target's status, the collector's last success and how far behind it is. Prometheus's own death still needs something outside; that is a known gap.

**10. How do you know a dashboard really works?**
CI starts the whole stack and runs every query. An empty panel fails the build.

## Teach-back questions for you
1. A counter reads 100, 160, 5, 65 at 15-second steps. What happened, and roughly how much did it really grow?
2. Explain p95 with the hostel queue, and why the warden should not rely on the average wait.
3. Our bucket limits include 250 ms and 500 ms, with nothing between. All logins take exactly 260 ms. What might p95 show, and why?
4. The collector freezes completely but its process stays alive. Which numbers on Monitoring health change, and why did we publish a time instead of an age?
5. Someone adds the label `session_id` to a metric. What happens to Prometheus over the next day?
