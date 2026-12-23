# `anomaly/store.py`, `schema.sql` and `__main__.py`

## What these files are for
The loop that wakes up, scores finished buckets, saves findings and publishes metrics.

```mermaid
sequenceDiagram
    participant J as Anomaly job
    participant D as Events database
    participant P as Prometheus
    loop every 15 seconds
        J->>D: how far has the collector read?
        Note over J: no complete new bucket? then done
        J->>D: work out six numbers for the new bucket
        J->>D: read four weeks of those numbers
        Note over J: score with both methods
        Note over J,D: one transaction
        J->>D: save anomalies and the new position
    end
    P->>J: read scores every 15 seconds
```

## The most important idea: follow the collector, not the clock
At 12:05:01 the bucket 12:00–12:05 is over, but the collector may not have read its last events. If the collector is down, the bucket is even empty. Scoring by the clock would report "nobody logs in!". So the job asks `collector_state` how far **both** streams are read.
- *If removed:* every collector outage becomes a false login outage.
- **Hostel:** the warden does not say "nobody came today" while the clerk with the register is still on the way.

## Details worth knowing
- **`GRACE` of 10 seconds**: Keycloak saves an event a moment after it happens.
- **First run skips the bucket in progress.** It is only partly covered and would look like a drop.
- **`bucket_metrics`**: six ready-made numbers per bucket. Four weeks are about 8,000 rows. Reading the raw counts each time would mean far more.
- **`update_metrics` recounts instead of adding.** So repeating it is harmless (*idempotent*, as in M1).
- **`save`**: anomalies and the new position in one transaction. After a crash, neither is saved, and the bucket is scored again.
- **`first = rows[0] + BUCKET`**: the oldest bucket began in the middle, so it is not used.
- **`KEEP_DETAIL`**: detail is deleted after 35 days, hourly totals stay.
- **`publish`**: no history means **no series**, not a 0. A 0 would claim "perfectly normal".
- **`any(...)` in `ACTIVE`**: after downtime, one round scores many buckets. If only the last one counted, an attack during the downtime would raise no alert.
- **Not `event_counts_hourly` for the baselines:** hourly numbers cannot be compared with 5-minute buckets. They serve the week-on-week chart.
