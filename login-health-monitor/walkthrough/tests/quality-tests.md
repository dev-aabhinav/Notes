# `tests/test_quality.py` and `tests/test_normal_week.py`

- **`test_delays_match_the_live_measurement`**: the most important one. The simulation must give about the same detection times as the real system in M6. If it does not, its other numbers are worthless.
- **`test_fixed_limits_miss_the_slow_attack_as_they_did_live`**: 0 of 8 live, so also 0 here.
- **`test_held_needs_the_whole_waiting_time`**: four checks in a row are not enough for `for: 1m`, five are.
- **`test_a_week_with_gaps_is_not_sold_as_a_week`**: if the computer slept for three days, the report must say so.

**A mistake worth remembering:** the first version of the live comparison failed. The test replaced the random generator, and so put the same attack into the week 12 times. The detector was right, the test was wrong. A failing test asks a question. It does not say who is guilty.
