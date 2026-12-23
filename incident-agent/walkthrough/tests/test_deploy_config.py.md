# `tests/test_deploy_config.py`

Some values are written in two files. If one changes and the other does not, nothing crashes, but something quietly stops working. These tests catch that.

- **Realm file up to date**: build it again and compare.
- **No secret in the realm file**: every `secret` and `value` must be a `${...}` placeholder.
- **Pool alert at 90%**: if someone raises the pool to 50, an alert at 18 would fire in normal traffic.
- **Every variable is in `.env.example`**: `used <= documented` asks whether one set is contained in the other.
- **Ports only on 127.0.0.1**: `assert ports` comes first. *Without it,* a pattern that matches nothing would give an empty list, and the test would pass without checking anything.
- **`init_env`**: local passwords are filled in and differ from each other; outside keys stay empty.

`find` stops with a clear message if a pattern is not found, for the same reason: a check that finds nothing must fail.
