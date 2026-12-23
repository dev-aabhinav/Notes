# `prometheus/rules/login_recording.yml`

## What this file is for
Calculates the important numbers once and saves them under a name, so dashboards and alerts share one definition. **Hostel:** every 15 seconds the guard also fills in a summary line: "98% let in, the slowest 1 in 20 waited 77 ms".

## Concepts, first time they appear

**`rate(counter[5m])`**: how fast a counter grows, per second, averaged over 5 minutes. A counter by itself ("4,312 logins since start") says nothing about now.
- It also handles restarts: when a counter falls back to 0, `rate` does not report a negative number.
- It needs **two samples**. A brand-new series gives nothing at first, and the event that created it is never counted.
- **`increase(x[5m])`** is the same thing times 300: the growth over the window.

**`sum(...)`** adds up all series. **`sum by (le) (...)`** adds them up but keeps the label `le` apart.

**Order matters: `sum(rate(x))`, never `rate(sum(x))`.** If one of several servers restarts, the sum dips and `rate` takes the dip for a restart of everything.

**Histogram:** a set of counters, one per limit. `le="0.1"` counts requests that took 0.1 s **or less**, so each bucket includes the smaller ones.

**`histogram_quantile(0.95, ...)`** finds the bucket where the 95th percentile falls and assumes values are evenly spread inside it.
- It **must keep `le`** in `sum by (le)`. Without it there are no buckets left.
- You cannot average percentiles: the mean of two p95 values is not the p95 of both groups. Add the buckets first, then compute.

## Line by line

**`login:attempts:rate5m`**: the name says level, metric, operation. Colons are reserved for recording rules, so you can tell at a glance that a number is derived.

**`... or vector(0)`** in failures: before the first failure Keycloak has no failure series at all. In PromQL "nothing" minus something is nothing, so a perfect system would show an empty success rate. `vector(0)` supplies a zero.

**`login:attempts:rate5m > 0`** in the success ratio: a comparison **filters**. With no attempts the series disappears, and the result is "no answer".
- *Without it:* 0 divided by 0 gives NaN ("not a number").
- *If we replaced it by 100%:* a total outage would look perfect.

**The latency rules**: the buckets are saved first and used three times, which avoids repeating the expensive part.

**`login:latency_seconds:mean`**: sum of durations divided by their count. In our test, 10 slow logins in 100 give a mean of 0.12 s but a p95 of 0.75 s. The average hides them.

**`uri=~"/realms/.*"`**: `=~` matches a pattern. Health checks and admin calls are left out, because they are many and quick and would water down the error ratio.
