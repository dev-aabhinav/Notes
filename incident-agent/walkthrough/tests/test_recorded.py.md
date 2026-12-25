# `tests/test_recorded.py`

Replays what the real systems answered during two faults.

- **`replay`** builds a small server from the recording. It finds an answer by path and query.
- **If you change a query, these tests fail**, because the recording has no answer for it. That is intended: record again with `scripts/record_responses.py`.
- **Rotated secret**: three traces must be there. The error code, no user names, and the change by an administrator. Together they tell this fault from an attack.
- **Crashed Keycloak**: Keycloak is gone, its database is not, and exactly one of the twenty answers is missing.
- **No secrets in the recordings**: these files are public. Every login token starts with `eyJ`, so that is easy to search for.
