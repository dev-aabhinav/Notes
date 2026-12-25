# `bench/detection.py`

## What this file is for
Repeats every fault, measures how long the alert took, and splits that time into its parts. **Hostel:** not one fire drill but eight, at different hours, with a note of who lost how many seconds: the smoke detector, the guard, or the person ringing the bell.

## Block by block

**`split_time`**: the heart of the file. Four steps that add up to the whole:

| Step | From → to | Where the time comes from |
|---|---|---|
| `visible` | fault → the rule's condition is true in the data | Prometheus: the rule's own query, asked again for every second of the past |
| `check` | → a rule check sees it (alert is *pending*) | `ALERTS_FOR_STATE`, a metric Prometheus writes itself |
| `for` | → the alert fires | `starts_at` in the message |
| `delivery` | → the message arrives | `received_at`, the receiver's clock |

- **"The unbroken stretch"**: a condition can be true, false and true again. Only the last stretch led to the alert. *If removed:* an early flicker would count as "visible" and the next steps would look slower than they were.
- **Accuracy:** `ALERTS_FOR_STATE` holds whole seconds. So a rule without `for:` can show up to 1 second there.

**`wait_for_phase`**: varies the starting moment.
- *If removed:* every fault would start right after "calm", which follows the same 15-second cycle as the alerts. We would measure one moment again and again.
- **Buckets get even spacing, not chance.** Eight random starts can easily miss the last minute of the bucket, and with it the worst case. Even spacing cannot (*stratified sampling*).

**`wanted_alerts`**: for attacks, fixed limits and the anomaly job are judged separately.

**`HOLD_MINUTES`**: attacks go on after the first alert. *If removed:* the faster detector would stop the test before the slower one could answer.

**`describe`**: saves the commit, machine, versions, rules and traffic next to the results. *If removed:* in three months nobody could say what was measured. It never reads passwords.

**`record["error"]`**: a run that failed for technical reasons is written down, not silently skipped.
