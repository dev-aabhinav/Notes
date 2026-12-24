# `tests/test_anomaly.py` and `tests/test_anomaly_store.py`

## `test_anomaly.py`: invented series, known answers
- **Hand-calculated baselines.** Two buckets with 40 and 20, 22 empty: the mean is 60 ÷ 24.
- **One test per rule against false alarms.** Each has a case that only that rule stops.
- **`test_missing_bucket_counts_as_zero_logins`**: the outage case.
- **`test_rolling_gets_used_to_a_long_attack...`**: six buckets with 40 failures. Rolling flags only the first. That bucket raises the mean and the standard deviation, which hides the rest. This is called **masking**. Seasonal flags all six.
- **`test_only_the_rolling_method_is_fooled_by_normal_mornings`**: this began as "a normal week raises nothing" and **failed**. I did not raise the limits until it passed. I checked more simulated weeks, saw that only the rolling method was fooled and only in the morning, and changed which method decides. The test now records that weakness.
- **Seeded randomness**: random, but the same every time, so a failure can be repeated.

## `test_anomaly_store.py`: a real PostgreSQL
- **`test_waits_for_the_collector`**: the clock says 12:20, the collector is at 12:09. Nothing may be scored.
- **`test_a_failed_save_keeps_the_position`**: makes saving fail on purpose and checks that nothing is half saved.
- **`test_catches_up_after_downtime`**: six missed buckets in one round.
