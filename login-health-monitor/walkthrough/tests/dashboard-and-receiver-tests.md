# `tests/test_dashboards.py` and `tests/test_receiver.py`

## Dashboards
- **`test_json_matches_the_generator`**: the saved JSON must be exactly what `build.py` produces. It catches two mistakes: someone edits the JSON by hand, or changes `build.py` and forgets to run it.
- **`test_every_dashboard_explains_itself`**: the first panel explains the dashboard, and each other panel has a description.
- **`test_no_leftover_dashboards`**: a renamed dashboard must not leave its old file behind, or Grafana would show both.
- **`test_pool_limit_matches_the_compose_file`**: the number 20 is written in two places. If only one changes, the red line in the chart would be wrong.
- **`spec_from_file_location`**: loads `build.py` by its path, because `grafana/` is a folder of files and not a Python package.

These tests do not run a query. `scripts/check_dashboards.py` does that against a running stack.

## Receiver
- **The `ask` fixture** starts the real server on a free port and stops it afterwards. So the tests use real HTTP, like Alertmanager.
- **`yield`** in a fixture: everything after it is cleaning up, also when the test fails.
- **`daemon=True`**: the thread cannot keep the test run alive by itself.
- **`test_one_record_per_alert_with_the_arrival_time`**: the time is passed in, not read from the clock, so the result is always the same.
- **`test_a_broken_message_is_refused_and_not_saved`**: three kinds of nonsense, answer 400, file still empty. *If a half message were saved,* `chaos` would stumble over it later.
