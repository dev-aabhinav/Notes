# `tools/http.py`

Small and important: the nurse may look at the patient and may not treat them.

- **`refuse_writes`** runs before every request. Anything other than a GET raises an error, with one exception: logging in to Keycloak needs a POST.
- **`event_hooks={"request": [...]}`** is how httpx calls our function. The rule is in one place, so no tool can forget it.
- **What if we removed it?** Nothing would change today, because the tools only read. It protects against a later mistake. The second lock is Keycloak itself: the agent's account has no right to change anything.
- **`timeout=8`**: how long one request may take. httpx has a default of 5 seconds. During an incident, everything is slower.
- **`transport`**: the part of httpx that really sends the request. Tests put in one that replays recorded answers.
- **`# noqa: S105`**: tells the linter that this "token" is a path and not a password.
