# `alertmanager/alertmanager.yml`

## What this file is for
Decides who hears about an alert, when, and how often. **Hostel:** the desk clerk. If the power is out, the clerk says so once, and does not also call about every dark room.

## `route`: the timing

```mermaid
sequenceDiagram
    participant P as Prometheus
    participant A as Alertmanager
    participant R as Receiver
    P->>A: DatabaseDown fires
    Note over A: group_wait: 10 s
    A->>R: message 1
    P->>A: DatabasePoolNearlyFull, HighErrorRate, CollectorLagging
    Note over A: suppressed, cause already known
    P->>A: DatabaseDown is over
    Note over A: group_interval: up to 2 min
    A->>R: resolved
```

- **`group_by: [area]`**: alerts with the same `area` share a message.
- **`group_wait`**: collect related alerts before the first message. *If 0:* a symptom arriving one second before its cause is already sent.
- **`group_interval`**: the pause before reporting any change, "resolved" included. That is why "resolved" took about two minutes in the live test although Keycloak was back sooner.
- **`repeat_interval`**: remind if nothing changed.
- **`routes`**: critical alerts get shorter times. A value not repeated here is inherited from above.

## `inhibit_rules`
- **`source_matchers`**: the cause. **`target_matchers`**: what it silences.
- **`=~`** means "matches this pattern", and `|` means "or".
- *If removed:* the database outage would have sent four alerts instead of one.
- **It depends on order.** Alertmanager checks at the moment of sending, so the cause must fire first. That is why causes have the shortest `for:`.
- **`RecentOutage`** keeps silencing for 8 minutes after an outage. See `availability.yml.md`.
- **By name, not by severity.** "Critical silences warning" is shorter, but then a Keycloak outage would hide a dead collector, which is a separate problem.
- A misspelled name is not an error. It just never matches. A test in `test_repo_rules.py` checks every name.

## `receivers`
**`send_resolved: true`**: also report the end. *If removed:* the log shows when trouble began, never when it stopped.
