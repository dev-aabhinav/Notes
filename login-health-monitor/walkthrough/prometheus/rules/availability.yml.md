# `prometheus/rules/availability.yml`

## What this file is for
Alerts that ask "is it running at all?". **Hostel:** a meter no longer answers the guard. These alerts name **causes**, and in Alertmanager they silence the symptoms they produce.

## The pieces of an alert, using `KeycloakDown`

**`groups:` / `name:`**: rules live in groups. Rules in one group are evaluated in order, on the same schedule.

**`alert: KeycloakDown`**: the name. The runbook heading must match it.

**`expr: up{job="keycloak"} == 0`**
- `up` is written by Prometheus after every scrape: 1 for success, 0 for failure.
- In PromQL, `== 0` is a **filter**. It keeps only series whose value is 0, and each series kept becomes one alert.
- *Subtle point:* if a target is removed from the config, `up` disappears instead of becoming 0, and nothing fires. `absent()` handles that case.

**`for: 30s`**: the condition must hold at every check for 30 seconds.

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Pending: up == 0
    Pending --> Inactive: target answers again
    Pending --> Firing: still down after 30 s
    Firing --> Inactive: target answers again (resolved)
```

- *If removed:* one lost scrape rings the bell. That is how alert fatigue starts.
- *If much longer:* fewer false alarms, slower detection. It might also fire after its symptoms, and then it can no longer silence them.

**`labels:`** are for machines. `severity` decides the route; `area` decides which alerts share a message.

**`annotations:`** are for people. `{{ $labels.job }}` is filled in from the alert's labels. `runbook_url` says what to do next.

**Labels or annotations?** Labels identify an alert. Never put a changing value such as "7.3%" in a label: every change would create a new alert.

## The other three
- **`DatabaseDown` uses `pg_up`, not `up`.** The exporter keeps running when PostgreSQL dies. It answers Prometheus happily and reports `pg_up 0`. With `up` we would never notice.
- **`CollectorDown`** is a warning: logins still work, and nothing is lost if it returns within 14 days.
- **`TargetDown`** covers everything else: `job!~"keycloak|collector"`. New targets are covered automatically. *If the exclusion were removed:* one fault, two alerts.

It was critical in M0. It is a warning now, because the critical targets have their own alert.
