# `tests/test_chaos.py`

Tests without Docker.

- **`fake_fault`** writes "inject" and "revert" into a list. The order in the list is what we check.
- **Undone after Ctrl-C**: Python turns Ctrl-C into `KeyboardInterrupt`, which the test raises itself.
- **Half-finished injection**: `inject` fails, and `revert` must still run.
- **`test_expected_alerts_exist`** uses `==`. It finds a misspelled alert name, and also an alert that no fault can set off.
- **`test_reset_continues_after_a_failure`**: the first fault cannot be undone, and the second must be undone anyway. `monkeypatch` swaps the real catalogue for a fake one during this test.
- **`test_reset_undoes_admin_changes_last`** protects the order, which looks accidental but is not.
- **The two attacks** are checked for what makes them different: how many accounts and how many addresses.

In `tests/test_repo_rules.py`, **`test_the_agent_cannot_import_the_answers`** is new. It reads the agent's folders and fails if a file imports `chaos`, `eval` or `simulator`. An agent that can read the answer key is not being tested.
