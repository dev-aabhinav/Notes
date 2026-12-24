# `deploy/prometheus/tests/alerts_test.yml`

Tests the alert rules without waiting for a real failure. `promtool` replays invented numbers through the real rules, much faster than real time.

- **`rule_files`**: the real file, not a copy. *With a copy,* the test could pass while the real rule is broken.
- **`values: "0+90x30"`**: start at 0 and add 90 at each of 30 steps. That is a counter.
- **`"1x5 0x12"`**: the value 1, repeated 5 more times (six samples), then 0 thirteen times.
- **`eval_time`**: the moment to look. **`exp_alerts: []`** means nothing may fire.

## Why these cases
- **Target down** is checked at 80 s and at 90 s, just before and just after the 30 seconds are over. That proves `for:` works, and not only that the alert fires at some point.
- **Errors** has two versions: real 500s, which must fire, and wrong passwords plus failed health checks, which must not. The second one protects the two filters explained in `alerts.yml.md`.
- **Slow requests** puts everything between 1 and 2 seconds. The expected 1.95 s is the estimate: 95% of the way through that bucket.
- **Pool** uses 17 and then 18, the two sides of the limit.
- **Failed logins** includes many successful ones with an empty `error` label. *If the rule forgot `error!=""`,* those would set it off, and this test would fail.

A rule that only ever stayed silent in tests could also be a rule that can never fire. That is why each has both cases.
