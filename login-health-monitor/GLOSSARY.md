# Glossary

## The analogy: a hostel security office
| Real thing | In the hostel |
|---|---|
| Prometheus | A guard who reads every meter every 15 seconds and writes it down |
| Grafana | The wall of screens in the office |
| Fixed-threshold alert | "Ring the bell if more than 5% are turned away at the gate for 2 minutes" |
| Alertmanager | The desk clerk who decides whom to call, and does not call twice for one problem |
| Event collector | A clerk who copies names from the gate register every few minutes |
| Anomaly detection | The old warden who knows the gate is quiet at 3 a.m. |
| p95 | How long the slowest 1 in 20 people waited |
| Alert fatigue | A bell that rings so often that nobody listens |
| Fault injection | A fire drill, timed with a stopwatch |

## Metrics
- **Metric:** a named number measured over time.
- **Time series:** one metric with one exact set of labels. `up{job="keycloak"}` and `up{job="prometheus"}` are two series.
- **Label:** a key=value tag on a metric.
- **Cardinality:** how many different series exist. Using user names as labels makes one series per user, which can exhaust Prometheus's memory.
- **Counter:** only goes up, and restarts at 0 when the process restarts. Example: total failed logins. *A door counter.*
- **Gauge:** goes up and down. Example: memory in use. *People in the building now.*
- **Histogram:** counts how many observations were at or below each limit, for example "under 100 ms: 90, under 250 ms: 97". Percentiles can be estimated from it.
- **Percentile (p95):** 95% of values are at or below this one.

## Prometheus
- **Scrape:** one HTTP read of a target's `/metrics` page.
- **Pull vs. push:** in pull, the monitor asks; in push, the service sends. With pull, silence is itself a signal.
- **Exporter:** a small program that translates something else's numbers (PostgreSQL, the host) into Prometheus format.
- **PromQL:** Prometheus's query language.
- **`up`:** a metric Prometheus creates itself: 1 if the last scrape worked, 0 if not.
- **Evaluation interval:** how often rules are checked.
- **`for:`** how long a condition must stay true before the alert fires.
- **Pending / firing:** condition true but `for:` not finished / finished, alert sent.
- **promtool:** the command-line tool that checks config and tests rules.

## Alertmanager
- **Grouping:** several related alerts become one message.
- **Inhibition:** one alert silences others that it causes.
- **Routing:** choosing the receiver, by labels.
- **`group_wait`:** a short wait before the first message, so related alerts can join it.

## Statistics
- **Baseline:** what we consider normal.
- **z-score:** (value − mean) ÷ standard deviation, or "how many typical wobbles away from average".
- **Median:** the middle value after sorting. One huge value barely moves it.
- **MAD:** median absolute deviation: take each value's distance from the median, then take the median of those distances. A spread measure that ignores a few extreme values.
- **Seasonality:** a pattern that repeats, such as busy days and quiet nights.
- **Precision:** of all the alarms raised, how many were real?
- **Recall:** of all the real problems, how many raised an alarm?

### Worked example: why MAD beats standard deviation here
Counts: 2, 3, 3, 4, **100**.
- Mean 22.4 and standard deviation about 38.8, so 100 has a z-score of only about 2. The spike hides itself by inflating both numbers.
- Median 3. Distances from it: 1, 0, 0, 1, 97, so MAD is 1. The value 100 is 97 MADs away: impossible to miss.

## Engineering
- **ADR:** a short record of one decision, the alternatives and the reasons.
- **CI:** the same checks run by GitHub on every push.
- **Idempotent:** safe to repeat; the result is the same as doing it once.
- **Least privilege:** give each part only the access it needs.
