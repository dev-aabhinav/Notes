# `chaos/runner.py`

## What this file is for
Runs one fault from start to finish. **Hostel:** a fire drill with a stopwatch. Start it at a known moment, see when the bell rings, then put everything back.

## Block by block

**`Log`**: one JSON record per line, written at once.
- *If it wrote everything at the end:* a crash halfway would lose the whole run.

**`wait_for_calm`**: 45 seconds without any alert, pending ones included, and every alert sent before must be reported as resolved.
- *If removed:* `RecentOutage` from the last outage would silence the next fault, and we would measure "never detected". Or an old alert would be counted as the new one.
- **Why "resolved" matters:** the first version asked only Prometheus, and a "resolved" message from the previous fault arrived 28 seconds into the next one. As long as Alertmanager still holds the old group, a new alert counts as a *change* to it and waits up to 2 minutes (`group_interval`) instead of 10 seconds (`group_wait`). Our measurement would then be wrong by up to 2 minutes.
- This is why `run all` takes over an hour.

**`run_scenario`**
- **`begin` is noted before the command runs.** Killing a container takes a moment. Starting the clock afterwards would make us look faster than we are.
- **`already_received`**: count the alerts before the fault, so only new ones matter.
- **`alert["received_at"]`**: the receiver's own time. We look only once a second; using "now" would add up to a second.
- **`detected` keeps the first match**, so a repeated alert cannot change the result.
- **`finally:`** undoes the fault after success, an error and Ctrl-C. *If removed:* a mistake in our program leaves Keycloak broken.
- **`time.monotonic()`** for waiting: a clock that never jumps. The normal clock can be corrected while we wait.

**`undo_everything`**: for the one case `finally` cannot handle, a hard kill (`kill -9`). One failing undo must not stop the others.
