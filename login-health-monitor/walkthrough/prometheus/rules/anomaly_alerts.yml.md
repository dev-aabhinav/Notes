# `prometheus/rules/anomaly_alerts.yml`

## What this file is for
Turns findings of the anomaly job into alerts, so they are grouped, silenced and logged like all others.

## Rule by rule
**`anomaly:active`**: "seasonal, or rolling if seasonal has no opinion".
- **`A or B`** in PromQL: all of A, plus those of B whose labels are not in A. So for each detector, rolling counts only where the seasonal series does not exist.
- That is why the job must not publish a 0 when it has no history: the 0 would win.

**`SuspiciousActivity`**: `observed and on (detector) active == 1`.
- `and` keeps the **left** value. So `$value` is 25 failed logins, not the 1. Turned around, the message would say "at 1".
- **No `for:`**. The result already covers 5 minutes. Waiting for a second one would add 5 more.

**`LoginsDropped`**: `unless on () max_over_time(ALERTS{alertname="RecentOutage"}[5m])`
- `unless` removes the result if the right side exists.
- After an outage, the last bad bucket is scored up to 6 minutes later and stays the newest for 5 more. `RecentOutage` lasts only 8. *If removed:* some outages end with "logins dropped!" when all is well again: the M3 lesson in a new place.

**`AnomalyJobDown` / `AnomalyJobLagging`**: who watches the watchman? Lagging has three cases: rounds fail, rounds succeed but nothing new is scored, or it never scored at all.

**Not inhibited by `KeycloakDown`:** `SuspiciousActivity`. An attack may be the reason Keycloak is down.
