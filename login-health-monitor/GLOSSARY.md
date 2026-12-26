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

## Login systems (M1)
- **Realm / client / service account:** a separate world of users / an app that uses Keycloak / a program's own login.
- **Access token / refresh token:** a short-lived pass / a longer-lived slip used to get a new pass.
- **Authorization code flow:** the browser gets a one-time code, and the app swaps it for tokens.
- **PKCE:** proof that the app swapping the code is the one that asked for it.
- **Scope / audience:** what a token may be used for / whom it was issued for.
- **Credential stuffing:** trying leaked name and password pairs on many accounts. **Brute force:** trying many passwords on one account.

## Collecting data (M1)
- **Polling:** asking repeatedly for news.
- **Watermark (bookmark):** how far we have read.
- **At-least-once:** nothing is missed, but something may arrive twice.
- **Deduplication:** ignoring the second copy, here by event ID.
- **Transaction:** a group of changes that all happen or none do.
- **Upsert:** insert a row, or update it if it exists.
- **HMAC:** a hash that needs a secret key.
- **Reconciliation:** comparing two independent records of the same thing.

## Generating traffic (M1)
- **Poisson distribution:** how many independent arrivals to expect in a period.
- **Open loop / closed loop:** users arrive on schedule / each waits for the previous answer.
- **Coordinated omission:** a closed-loop test hides slowness, because it sends less while the server is slow.

## Metrics in practice (M2)
- **`rate` / `increase`:** a counter's growth per second / over the whole window.
- **Recording rule:** a query whose result is saved as a new metric.
- **`le`:** "less than or equal", the label holding a bucket's limit.
- **`histogram_quantile`:** estimates a percentile from buckets.
- **Relabeling:** changing or dropping labels and metrics while they are read.
- **Churn:** series constantly ending and starting, usually because a label holds an ID.
- **Connection pool:** a set of open database connections shared by many requests. *A few keys that people borrow and return.*
- **Garbage collection (GC):** Java pausing to clean up memory.
- **Provisioning:** configuring a tool from files at startup.
- **Snapshot (gauge sampling):** a gauge shows only the moment it was read. What happens between two reads is invisible.

## Alerting (M3)
- **Pending / firing / resolved:** the condition is true but not yet for long enough / long enough / over.
- **Cause / symptom:** the database is down / logins fail.
- **Grouping:** several alerts in one message.
- **Inhibition:** holding back an alert because its cause is already firing.
- **Silence:** a person mutes alerts for a while, for example during planned work.
- **Webhook:** a program tells another one about an event by calling its web address.
- **Runbook:** written steps for handling an alert.
- **`absent()`:** true when a metric does not exist at all.
- **Dead man's switch:** an alert that always fires; its *absence* means the monitoring is dead.
- **Negative control:** breaking something on purpose to see that the test notices.

## Anomaly detection (M4)
- **Baseline:** what is normal, used for comparison.
- **z-score:** distance from normal, in units of the usual variation.
- **Standard deviation:** the typical distance from the mean.
- **Median:** the middle value after sorting. One extreme value does not move it.
- **MAD (median absolute deviation):** the middle of all distances from the median.
- **Robust:** not easily distorted by a few extreme values.
- **Seasonality:** a pattern that repeats, such as every day or week.
- **Rolling window:** always the most recent stretch of time.
- **Masking:** an anomaly raises the baseline and so hides the next one.
- **Baseline poisoning:** an attacker makes bad behaviour look normal by repeating it.
- **Cold start:** a new installation has no history yet.
- **Backfill:** adding data for past times. Ours is invented.
- **Roll-up:** fine detail summed into bigger steps, here hours.

## Fault injection (M5)
- **Fault injection / chaos engineering:** causing trouble on purpose to see whether the system notices and recovers.
- **Proxy:** a program in the middle that passes traffic on.
- **Toxic:** Toxiproxy's word for a fault on the way, such as a delay.
- **Round trip:** one question to the database and its answer. Many round trips turn a small delay into a big one.
- **Network partition:** both sides run, but cannot reach each other.
- **Checksum (SHA-256):** a fingerprint of a file. A single changed byte gives a different one.
- **Monotonic clock:** only moves forward; right for measuring how long something took.
- **CPU quota:** how much processor time a container may use.

## Measuring (M6)
- **Detection time:** from the start of a fault until the alert reaches a person (here: the receiver).
- **Median:** the middle value after sorting. Half the runs were faster, half slower.
- **Baseline measurement:** the numbers before a change. Without them "faster" means nothing.
- **Control:** something you did not change. If it changes too, something else is going on. Here: the anomaly job.
- **Stratified sampling:** spreading the tries evenly over all situations instead of trusting chance.
- **Raw data:** every single run, not only the summary, so others can check the result.
- **Side by side:** several independent copies measured at the same time on one machine.

## Judging a detector (M7)
- **Precision:** of all alarms, the share that was real.
- **Recall:** of all incidents, the share that was found.
- **False alarm (false positive):** an alarm without an incident.
- **Miss (false negative):** an incident without an alarm.
- **Labelled data:** cases whose true answer is known.
- **Tuning on the test data:** changing the detector until it does well on the very cases used to judge it. The result then means nothing.
- **Seed:** the starting number of a random generator. The same seed gives the same "random" data.
- **Overhead:** what the watching itself costs.
- **Interpolation:** guessing a value between two known points. Prometheus does it for percentiles inside a bucket.
