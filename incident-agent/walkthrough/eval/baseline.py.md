# `eval/baseline.py`

Records normal traffic. It answers the question "how do you know your alert limits make sense?" with data.

- **`QUERIES`**: the same expressions as in the alert rules, without the limits, so the numbers can be compared directly.
- **`or vector(0)`**: when there has never been a 5xx answer, the series does not exist, and the division gives *nothing* and not 0. `vector(0)` supplies the zero.
- **`{{{LOGIN}...}}}`**: in an f-string, `{{` means a real `{`. The inner braces insert the variable.
- **`query_range` with `step: 10`**: one value for every ten seconds of the period.
- **`summarise`**: smallest, middle and largest value. The largest is what counts: an alert limit must be above it.
- **What gets saved:** date, commit, machine, settings, queries, summary **and** all raw values. Anyone can recalculate the summary.
- **`printenv` in the running container**: asks what rate it is really using. `.env` may have been edited after the start.
