# `prometheus/rules/login_alerts.yml`

## What this file is for
Alerts that ask "can people log in, and quickly?". **Hostel:** the queue is slow, or too many people are turned away. These are **symptoms**.

## Three ideas used everywhere

**1. A minimum volume.** `ratio > 0.05 and volume * 300 >= 5`
- `rate` is per second, so `* 300` gives the number in a 5-minute window.
- `and` keeps the left side only where the right side also has a result.
- *If removed:* at 3 a.m., one typo among two attempts is 50% failures, and someone gets woken up.

**2. `and` compares labels.** Both sides must have the same labels, or nothing matches. `on ()` means "ignore all labels".
- **This was a real bug.** `SlowLogins` compared a series without labels with one that has `le="+Inf"`. No error, valid syntax, and the alert **could never fire**. The unit test found it.

**3. Longer `for:` for noisier signals.** Errors and failed logins get 1 minute, latency 2 (before M6: 2, 2 and 5).

## Alert by alert
- **`HighErrorRate`**: 5xx only. A wrong password is not a server error.
- **`SlowLogins`**: p95 over 0.5 s. During development p95 was around 0.1 s, so this means about five times slower.
- **`LoginSuccessRateLow`**: a ratio, so it works at any traffic level above 20 attempts.
- **`ManyFailedLogins`**: a plain number. It catches an attack during busy hours, when the ratio barely moves.
- **`NoSuccessfulLogins`**: the case ratios cannot see.
  - `or vector(0)`: if no login was ever counted, the series does not exist. This supplies a 0 instead of "nothing".
  - `time() - process_start_time_seconds > 1800`: do not blame a Keycloak that started a minute ago.
- **`DatabasePoolNearlyFull`**: 16 of 20 in use, **or** anyone waiting. The second half matters because in-use counts jump around between two reads.
- **`CollectorLagging`**: the collector runs but does not succeed.
  - `time() - last_success`: this grows by itself if the collector hangs.
  - `absent(...)`: true when the metric does not exist, for a collector that never succeeded once.

## What it cannot see
Three failures a minute at 3 a.m. are many times more than usual, but far below 10. That is why M4 exists.

## Changed in M6
**Shorter `for:`.** The metric is an average over 5 minutes, so one slow login hardly moves it. That is already caution. Another 5 minutes of `for:` was the same caution twice, and took 301 of 364 seconds.

**`DatabasePoolNearlyFull`: `sum(max_over_time(agroal_awaiting_count[1m])) > 0`**
- **`max_over_time(x[1m])`**: the highest value of the last minute.
- **Why:** requests queue and give up together, in waves: 4, 2, 0, 0, 1, 3 ... With the current value, each 0 started `for: 1m` again. The highest value of a minute stays above 0 between the waves.
- **Why one blip still does not alert:** a single value stays visible for less than 60 seconds, and `for: 1m` needs 60. A test proves it.
- *If undone:* the alert was sent in 3 of 8 runs instead of 8 of 8.
