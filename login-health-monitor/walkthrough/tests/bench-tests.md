# `tests/test_bench.py`

A measuring tool with a bug produces confident nonsense, so it has tests.

- **`test_steps_add_up_and_ignore_an_earlier_flicker`**: made-up times with a known answer. The four steps must add up to exactly the whole.
- **`test_a_missed_fault_counts_as_worst...`**: two misses out of three make the *median* "missed".
- **`test_bucket_faults_are_spread_over_the_bucket`**: with a pretend clock, a start at the middle of the bucket.
