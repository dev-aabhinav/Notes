# `scripts/record_responses.py`

Records real answers, so that tests can replay them without Docker.

- **`Recorder`** sits where httpx sends requests. It passes them on and keeps a copy of the answers.
- **`_clean`** removes three things: the login token (never save a real one), the code positions of Java errors (long and unused), and admin events outside the window.
- **Why real answers and not invented ones?** An invented answer has the shape I *believe* is right. The tests would pass and the real system would not.
- **The price:** a recording gets old. If Keycloak changes its log format, these tests stay green. That is why there are also tests on the running system.
