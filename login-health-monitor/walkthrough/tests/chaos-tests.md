# `tests/test_chaos.py`

Tests the toolkit's own logic with a pretend stack. The real faults run in CI (two of them) and by hand.

- **`FakeTime`**: a clock that jumps forward whenever the code sleeps. A test of "wait 25 minutes" takes no time.
- **`test_the_fault_is_undone_whatever_happens`**: the most important one. It tries a normal error, Ctrl-C and an exit.
- **`test_other_and_resolved_alerts_do_not_count`**: an alert from before the fault, another alert, and a "resolved" message. None of them is a detection.
- **`test_nothing_is_injected_while_alerts_are_active`**: no fault without calm first.
- **`test_every_expected_alert_exists`**: a misspelled alert name would look like "never detected".
