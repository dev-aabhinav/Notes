# `api/internal/httpapi/health.go`

Two probes, two different questions:

| | `/healthz` (liveness) | `/readyz` (readiness) |
|---|---|---|
| Question | Is the process alive? | Can it serve real requests now? |
| Checks | nothing | Postgres and Redis pings, 2 s timeout |
| Failing means | the platform **restarts** the container | the load balancer **stops sending traffic** until it passes again |

*Why not check the database in `/healthz`?* If Postgres blips, every API
container would fail liveness and be restarted at once, turning a short
database hiccup into a full outage (and a thundering herd of reconnects).
Readiness takes instances out of rotation without killing them.

`handleReadyz`:
- `context.WithTimeout(r.Context(), 2*time.Second)`: a hung dependency cannot
  make the probe hang.
- Runs every check, records `ok`/`error` per name, and returns 503 if any
  failed. The response says *which* dependency is down, and the reason is
  logged (not returned: no internal details in responses).
- `map[string]any`: a quick ad-hoc JSON object; fine for a two-field response.
