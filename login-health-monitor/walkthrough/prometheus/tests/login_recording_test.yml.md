# `prometheus/tests/login_recording_test.yml`

Feeds invented counters to the real rules.

- **`"0+3x40"`**: start at 0 and add 3, forty times. With one sample per 15 s that is 12 per minute.
- **Expected answers are worked out by hand.** 12 good and 3 bad logins make 15 attempts and 80% success.
- **`"50x40"`**: a counter stuck at 50, so nobody is logging in. We expect *no* success ratio.
- **The p95 test:** 90 of 100 logins are quick and 10 take 0.5 to 1 s. The 95th login is the 5th of those 10, halfway through the bucket, so 0.5 + 0.5 × 5/10 = 0.75.
- **`round(...)`** hides differences such as 14.999999999999998. It also drops the metric name, which is why some expectations have no label.
- **Noise on purpose:** token refreshes and health-check errors are included, to prove that they are *not* counted.
