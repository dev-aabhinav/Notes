# M3 unit tests: `tests/unit/events.py`, `test_validate.py`, `test_transform.py`, `test_privacy.py`, `test_data_quality_doc.py`

## `events.py`: sample builders
`login()`, `login_error()`, `user_not_found()`, `admin_event()` each return a
**fresh, valid** event shaped exactly like Keycloak 26.8's (copied structure
from the recorded fixtures, fake values). A test breaks one field and knows
everything else is valid, so a failure points at exactly one cause.
`WINDOW`, `AS_OF`, `T0` give a fixed time frame: tests never depend on the
real clock (deterministic).

## Techniques worth naming in an interview
- **Table-driven tests**: `BAD_EVENTS` is a list of (name, stream, builder,
  expected rule). `pytest.mark.parametrize` turns it into 28 test cases with
  readable ids like `test_each_bad_event_...[bad ip]`.
- **Builders as lambdas**: each case builds its event lazily, so one case can't
  mutate data shared with another.
- **Valid neighbours**: every bad event is validated next to good ones, and
  the test checks the good ones stay valid. This catches rules that are too
  broad, not just rules that are missing.
- **Meta-test**: `test_every_rule_has_at_least_one_bad_event_case` compares the
  rule ids in code with the ids covered by tests. Add a rule without a test →
  red.
- **Golden data / no false alarms**: all 686 recorded real events must pass.
  A rule that's too strict fails here immediately.
- **Docs-as-tests**: `test_data_quality_doc.py` parses the rule table in
  `docs/DATA_QUALITY.md` and requires it to equal `RULES` (id, stream,
  description). Docs can't silently drift.
- **Privacy assertions**: `test_no_raw_ip_or_typed_username_or_token_id_reaches_the_output`
  renders the whole output as text and checks that forbidden values don't
  appear anywhere: a broad net that catches leaks through any column.

## Counts
Unit tests: 180 total (88 added in M3). Integration: 24 total (5 added).
All passed on 2026-12-21; CI green on the M3 push.
