# `simulator/keycloak.py`

## What this file is for
The simulator's HTTP client for Keycloak: log a user in, refresh their token,
log them out, and perform admin changes as a staff member. Each call makes
Keycloak record a real event. Standard library only (`urllib`).

**Analogy.** The drill volunteers' instructions for talking to the guard: how
to present a pass, renew it, hand it back, and how a warden files a change to
the residents list.

## Concepts
- **HTTP request**: method (GET/POST/PUT/DELETE), URL, headers, optional body.
  Response: **status code** (200 OK, 204 No Content, 400 Bad Request, 401
  Unauthorized, 409 Conflict...) and body.
- **Form body** (`application/x-www-form-urlencoded`): `a=1&b=2`, which OAuth
  token endpoints require. **JSON body** (`application/json`): the Admin API.
- **Access token / refresh token**: after login, Keycloak returns a short-lived
  **access token** (a signed **JWT**: three base64 parts, header.claims.signature)
  that apps send as `Authorization: Bearer <token>`, and a longer-lived
  **refresh token** used to get a new access token without the password.
- **`X-Forwarded-For`**: the header a reverse proxy adds to tell the server the
  original client IP. We set it ourselves to give each fake person an IP.

## Block by block
- **`KeycloakError(status, body)`**: an exception for *unexpected* responses.
  A wrong password is **not** an exception; it's a normal outcome returned as
  `None`.
- **`Tokens`**: the two tokens.
- **`__init__`**:
  - `ProxyHandler({})`: an `urllib` opener that **ignores proxy environment
    variables**. Keycloak is always local; a corporate proxy setting must not
    send these requests out of the machine (this build environment itself has an
    HTTPS proxy configured).
  - `_staff_tokens`: cache of admin tokens per staff member.
- **`_request`**: builds headers (always `X-Forwarded-For`), encodes a form or
  JSON body, adds a bearer token, sends with a **timeout** (a hung Keycloak must
  not hang the simulator forever). `urllib` raises `HTTPError` for 4xx/5xx; we
  catch it and return `(status, body)` so each caller decides which statuses
  are expected.
- **`password_login`**: POST to `/realms/{realm}/protocol/openid-connect/token`
  with `grant_type=password`. 200 → tokens (Keycloak records `LOGIN`); 400/401
  → `None` (records `LOGIN_ERROR`: `invalid_user_credentials`,
  `user_not_found` or `user_disabled`); anything else → `KeycloakError`.
- **`refresh`**: `grant_type=refresh_token` → `REFRESH_TOKEN` event. `None` if
  rejected (e.g. user disabled meanwhile).
- **`logout`**: POST to `/logout` with the refresh token → `LOGOUT` event,
  204 on success.
- **`_staff_token`**: logs a staff member in through the built-in `admin-cli`
  client (which already has the `kc-admin-api` scope the Admin API requires),
  caches the token until **30 s before** `expires_in`, so it never expires
  mid-request. Uses `time.monotonic()`, a clock that never jumps backwards
  (unlike wall-clock time, which NTP can adjust).
- **`_admin`**: Admin API call with the staff token; any status ≥ 400 raises.
- **`find_user_id`**: `GET /users?username=x&exact=true`: `exact` avoids
  "rohan.rao3" matching "rohan.rao32".
- **`create_user`**: POST `/users` with profile and password. **409 Conflict**
  (already exists) → `False`, which makes seeding idempotent: running `seed`
  twice creates nobody twice.
- **`update_user`**, **`set_enabled`**: PUT the user. Discovered in M1:
  Keycloak records disable/enable as a plain `UPDATE USER` admin event with
  representation `{"enabled": false}`, not as a distinct type; the transform
  (M3) will derive "disable"/"enable" from it.
- **`change_realm_role`**: fetch the role's representation, then POST (grant)
  or DELETE (revoke) it on `/users/{id}/role-mappings/realm` →
  `CREATE`/`DELETE` `REALM_ROLE_MAPPING` admin events.

## What would break if we removed...
- **`ProxyHandler({})`**: in environments with `HTTPS_PROXY` set, requests could
  be routed to an outside proxy and fail or leak.
- **The timeout**: a stuck Keycloak hangs a worker thread forever.
- **Treating 400/401 as `None`**: every wrong password would crash the visit.
- **The 30 s early expiry**: occasional 401s when a token expires between the
  cache check and the request.

## Testing
This module talks to a real server, so it's covered by running the simulator
against the stack and by the integration tests; the runner's logic is
unit-tested with a fake implementing the same methods.
