# `bench/overhead.py`, `p95.py`, `normal_week.py` and `charts.py`

## `overhead.py`: what does watching cost?
**Hostel:** the guards also eat in the canteen. How much?

- **Pausing** freezes a container completely: no processor time at all. So we see what Keycloak needs alone.
- **On, off, off, on, on, off ...** If we did all "on" first and all "off" later, a slow change such as Java warming up or more visitors would look like an effect of monitoring.
- **`SETTLE`**: one minute without measuring after each switch, because the collector first catches up.
- **`cpu_usage.total_usage`** is a counter of processor time. Two readings, difference divided by seconds = cores used. The same idea as `rate()`.
- **Memory without the file cache:** Linux uses free memory to remember files and gives it back when needed.
- **`finally: unpause`**: like every undo in `chaos/`.

## `p95.py`: what does an average hide?
- The database stalls for 2 seconds in every 20. So only the unlucky ones wait.
- Then it is slow all the time, for comparison.
- Both numbers come from the same logins in the same window, so the only difference is the way of summarising.

## `normal_week.py`: false alarms in real days
- **`start` writes the time, `finish` counts.** Nothing has to run in between except the stack, so you can close the terminal.
- **`days_watched`**: counts the scrapes that exist. A sleeping laptop has none. *If removed:* a week with four days asleep would be reported as seven quiet days.
- **`false_alarms`**: the same alert can be sent several times when its group changes. It counts once.

## `charts.py`
Draws from saved data only. The examples are the **first** matching case, not the best-looking one.
