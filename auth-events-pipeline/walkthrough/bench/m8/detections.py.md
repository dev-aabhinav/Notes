# `bench/m8/detections.py` (added in M9)

## What this file is for
It answers "which detections in this time range are real attacks, and which
are false?" and gives the **same answer as the dashboard's rules**, for any
session, from the warehouse and the session log.
- It applies both suspicious-activity rules exactly as
  `sql/summaries/suspicious_activity.sql` does: same thresholds, imported
  from `pipeline/summaries.py`; `user_disabled` left out; windows per UTC
  day.
- It counts only windows that **end** inside `[from, to)`, so earlier
  traffic on the same day can't add findings to a session.
- It takes the truth from the **session log**, never from the findings:
  - the target of each brute-force scenario is the account with the most
    failed logins during it;
  - the source of each spray is the IP with the most failed logins during
    it.

It prints every attack (flagged or not) and every finding (attack or FALSE,
and whether its peak window overlaps a spike), then one RESULT line.

**Plain English.** The warden's red list is checked against the timetable of
staged break-ins. Every name on the list that wasn't a staged break-in is a
false alarm, and the check notes whether that alarm went off during a crowd.

## Concepts (first time they appear)
- **Precision and recall in plain words.**
  - "Attacks flagged N of M" is recall: did we catch the real ones?
  - "False findings" measures precision: did we raise alarms that weren't
    attacks?
  A detector is judged on both: never alerting has no false alarms, and
  alerting on everyone catches every attack.
- **Labels from the experiment, not from the model.** The truth comes from
  what the bench *did* (the session log). Deciding "it was an attack because
  the rule fired" would be circular.

## Block by block
- `FAILURES`: the rule's input, `LOGIN_ERROR` without `user_disabled`. The
  date range starts one window before `from`, so a window ending just after
  `from` still sees its earlier failures.
- `BRUTE_FORCE`: the same sliding `count(*) OVER (PARTITION BY event_date,
  user_key ... RANGE BETWEEN window PRECEDING AND CURRENT ROW)` as the rule.
  `DISTINCT ON (user_key) ... ORDER BY n DESC` keeps each account's
  largest window ending in range.
- `SPRAY`: the same self-join as the rule, counting distinct accounts per IP
  in the hour before each failure.
- `TOP_ACCOUNT` / `TOP_IP`: the attacker's target or source during each
  scenario. It counts *any* error, so a brute force against a disabled
  account still appears in the list, as "not flagged".
- `scenarios(log)`: spike, brute-force and spray lines, with 5 s added to
  each end time to cover the last request.
- **Output:** the attacks table, the findings table, and
  `RESULT: attacks flagged X of Y; false findings Z (W with the peak window
  overlapping a spike)`.

## Cross-check
Run on the M8 session (12:45–16:45, old spike shape), it reproduced the M8
hand analysis exactly:
- attacks flagged 4 of 5 (the miss is the run against a disabled account);
- **24 false findings, 24 overlapping a spike**.

Output: `bench/results/2026-12-23-m9-spike-crowd/detections_m8_session_old_spike.txt`.
A new tool that agrees with an independent earlier analysis is the evidence
that it measures what it claims.

## What would break if removed
The M9 before/after comparison of the spike fix would rest on a one-off SQL
file tied to one day's spike times.
