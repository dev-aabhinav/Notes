# `eval/verify_faults.py`

Causes each fault once and measures which alerts reach Alertmanager, and after how many seconds. It checks the exercises before the doctor is tested with them.

- **`delivered()`** asks **Alertmanager**, not Prometheus. That is where the agent will get its alerts, so the time includes grouping.
- **`quiet()`** asks both, because Prometheus also knows alerts that are pending. *If a fault started while an old alert was still active,* its time would be wrong.
- **`time.monotonic()`**: a clock that never jumps. The normal clock can be corrected in the middle of a measurement.
- **`fault.expected_alerts <= set(first_seen)`**: are all expected alerts there? `<=` on sets means "is contained in".
- **`time.sleep(20)`** afterwards: more alerts often follow, and they are recorded too.
- **`SETTLE = 60`**: the rules look back one minute. Without the pause, the end of one fault would be in the numbers of the next.
- **It saves after every fault**: an interruption after 40 minutes does not lose everything.

These times are for **alerting only**. Diagnosis time is measured in M8.
