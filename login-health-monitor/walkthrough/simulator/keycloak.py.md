# `simulator/keycloak.py`

## What this file is for
Behaves like a browser, a mobile app and an administrator.

## `new_client`
One HTTP client per visit, with its own cookies and fake IP. *With one shared client*, the second person would arrive with the first person's cookies and already be logged in.

## Browser login (authorization code flow with PKCE)

```mermaid
sequenceDiagram
    participant B as Fake browser
    participant K as Keycloak
    B->>K: open login page, with hash(secret)
    K-->>B: page with a form, plus cookies
    B->>K: submit user name and password
    K-->>B: redirect containing a one-time code
    B->>K: code + original secret
    K-->>B: tokens
```

- **Why a code first?** The redirect URL ends up in browser history. A code is useless without the second step; a token would not be.
- **PKCE:** we first send a hash (`challenge`), later the original (`verifier`). That proves both requests came from the same app, so a stolen code cannot be used.
- **Finding the form:** a regular expression takes the `action` address. `html.unescape` turns `&amp;` back into `&`. It is fragile if the page changes, so we raise a clear error when no form is found.
- **`cookie.secure = False`:** Keycloak marks cookies Secure (HTTPS only). Browsers make an exception for localhost, httpx does not.
- **Status 200 after submitting means failure**: the form is shown again with an error. Success is a 302 redirect.

## Password login (mobile app)
One request. A wrong password gives **400 with `invalid_grant`**. I first assumed 401 and the simulator logged typos as faults. Now the error name is checked, so a misconfigured client (401, `invalid_client`) still shows up as a real error.

## `Admin`
- `create_people` first asks who exists and creates only the missing ones, so it is safe to run again (**idempotent**).
- `edit_person` saves a user without changes. That still creates an admin event, which gives us normal admin activity.
