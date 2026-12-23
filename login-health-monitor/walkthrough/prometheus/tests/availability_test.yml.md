# `prometheus/tests/availability_test.yml` and `alert_conditions_test.yml`

## What these files are for
Unit tests for the alerts. promtool replays invented samples through the real rules. **Hostel:** testing the bells with pretend emergencies.

## `availability_test.yml`: one alert in full detail
**`values: "1 1 0x10"`**: one value per 15 seconds. `0x10` means 0, then repeated 10 more times.

| Time | 0s | 15s | 30s | 45s | 60s |
|---|---|---|---|---|---|
| `up` | 1 | 1 | 0 | 0 | 0 |
| State | inactive | inactive | pending | pending | **firing** |

- We check **both sides of the boundary**: silent at 45s, firing at 60s. Testing only "it fires eventually" would pass with almost any `for:`.
- `exp_alerts: []` means "must not be firing".
- The second test drops one sample. It must never fire.

## `alert_conditions_test.yml`: when each alert fires and when it stays quiet
**`ALERTS`** is a metric that Prometheus writes about its own alerts. `count(ALERTS{alertname="X", alertstate="firing"})` checks the condition without repeating all the texts.

- **`0+10x160`**: start at 0 and add 10 each step, 160 times. That is how you write a counter.
- **The quiet tests matter most.** A busy hour and a quiet night with typos must raise nothing at all, not even a pending alert. An alert that fires is easy; one that stays silent when it should is the hard part.
- **"A slow attack at night"** expects silence although that is bad. It documents a known gap instead of hiding it.

## What they caught
`SlowLogins` could never fire, because of a label mismatch. Without the test I would have found out during a real slowdown, or never.

## What they do not prove
That Keycloak really exposes these metrics, or that the limits are well chosen. M5 to M7 cover that.
