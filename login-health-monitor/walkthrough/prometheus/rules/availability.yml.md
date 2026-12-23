# `prometheus/rules/availability.yml`

## What this file is for
The first alert: "a target stopped answering". **Hostel:** a meter has not responded to the guard for a full minute.

## Line by line

**`groups:` / `name: availability`**: rules live in groups. Rules in one group are evaluated in order, on the same schedule.

**`alert: TargetDown`**: the alert's name. The runbook heading must match it.

**`expr: up == 0`**: a PromQL expression.
- `up` is written by Prometheus after every scrape: 1 for success, 0 for failure.
- In PromQL, `== 0` is a **filter**. It keeps only series whose value is 0, and each series kept becomes one alert. Three targets down means three alerts.
- *Subtle point:* if a target is removed from the config, `up` for it disappears instead of becoming 0, and nothing fires. `absent()` handles that case.

**`for: 1m`**: the condition must hold at every check for 1 minute.

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Pending: up == 0
    Pending --> Inactive: target answers again
    Pending --> Firing: still down after 1m
    Firing --> Inactive: target answers again (resolved)
```

- *If removed:* one lost scrape rings the bell. That is how alert fatigue starts.
- *If much longer:* fewer false alarms, slower detection. This is the project's central trade-off.

**`labels: severity: critical`**: labels are for machines. Alertmanager will route on this in M3.

**`annotations:`** are for people.
- `{{ $labels.job }}` is filled in from the alert's own labels.
- `runbook_url` links to what to do next. *If removed:* the repo test fails.

## Labels or annotations?
Labels identify an alert and are used for routing and grouping. Annotations only describe it. Never put a changing value such as "current rate 7.3%" in a label: every change would create a new alert.
