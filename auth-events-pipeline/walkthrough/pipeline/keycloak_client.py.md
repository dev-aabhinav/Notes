# `pipeline/keycloak_client.py`

## What this file is for
The pipeline's read-only client for Keycloak's Admin REST API. It handles the
access token, timeouts and retries so that the extractor can just say
"give me this page".

**Analogy.** The clerk's routine at the guard's window: show your pass (token),
renew it shortly before it expires, and if the window is shut or the guard says
"busy, come back", wait a bit longer each time before trying again, but don't
keep coming back if the guard says "you're not allowed" (that won't change).

## Concepts
- **`requests.Session`**: reuses TCP connections between requests (faster) and
  holds settings. `trust_env = False` ignores proxy environment variables:
  Keycloak is always reached directly.
- **Client credentials grant**: the pipeline sends its client id and secret to
  the token endpoint and receives an access token for itself (no user involved).
- **Transient vs permanent errors**: network errors, timeouts, `429 Too Many
  Requests` and `5xx` server errors may succeed if retried. `400`, `403`, `404`
  mean the request itself is wrong or forbidden; retrying wastes time and hides
  the bug.
- **Exponential backoff with jitter**: wait 0.5 s, 1 s, 2 s... (doubling) times
  a random factor between 0.5 and 1.5. Doubling gives a struggling server room
  to recover; jitter prevents many clients that failed at the same moment from
  retrying at the same moment again (the "thundering herd").
- **`Retry-After` header**: a server can say how long to wait; we obey it.
- **Idempotent request**: safe to repeat. All our GETs are reads, so retrying
  them can't cause harm.

## Block by block
- **`RETRYABLE_STATUSES`**: `frozenset` (an immutable set) of 429, 500, 502, 503, 504.
- **Two exception types**: `KeycloakApiError` (permanent, carries the
  status) and `KeycloakUnavailableError` (gave up after all attempts). Airflow
  (M5) will retry the whole task on the second kind.
- **`__init__`**: everything that affects behaviour is a parameter: timeout,
  attempts, backoff base, the session, `sleep`, `clock`, `rng`. Tests inject
  fakes and get instant, exact behaviour. `requests_sent` and `retries` are
  counters for run metrics.
- **`_backoff(attempt, retry_after)`**: numeric `Retry-After` wins; else
  `base * 2^(attempt-1) * uniform(0.5, 1.5)`.
- **`_send(...)`**, the core loop, per attempt:
  1. Add `Authorization: Bearer <token>` (fetching a token if needed).
  2. Send with `timeout=self.timeout_s`. *Without a timeout*, `requests` can wait
     forever on a stuck connection, and the Airflow task hangs until killed.
  3. Connection error / timeout → remember the problem, retry.
  4. 200 → return the parsed JSON.
  5. 401 and the token not yet renewed in this call → drop the cached token,
     `attempt -= 1` (renewal isn't a failure), try again immediately. Only once:
     a second 401 means the client really isn't allowed (e.g. the missing
     `kc-admin-api` scope from M1), and looping would hide it.
  6. Other non-retryable status → raise `KeycloakApiError` at once.
  7. Retryable status → remember `Retry-After`, retry.
  8. Sleep the backoff unless this was the last attempt (no point sleeping
     before giving up).
  After the loop → `KeycloakUnavailableError` naming the last problem. The
  client secret is never put in messages (a test checks).
- **`_access_token()`**: cached until `expires_in - 30` seconds, measured with
  the monotonic `clock`. The token request itself goes through `_send` with
  `authenticated=False`, so token fetching gets the same retries.
- **`get_admin(resource, params)`**: GET `/admin/realms/{realm}/{resource}`.
- **`list_users(page_size)`**: offset paging (`first += page_size`) until a short
  page. The docstring explains why offset paging is acceptable here but not for
  events: the user lookup is refreshed every run, so a user missed once is
  picked up next time; a missed *event* would be lost for good.

## Edge cases and tests (`tests/unit/test_keycloak_client.py`)
| Case | Test |
|---|---|
| Token fetched once, sent as Bearer; URL; timeout passed | `test_token_is_fetched_once_and_sent_as_bearer` |
| Renewal 30 s before expiry | `test_token_is_renewed_shortly_before_it_expires` |
| 401 → one renewal, no sleep | `test_a_401_renews_the_token_once_and_retries` |
| Second 401 raises | `test_a_second_401_is_not_retried_forever` |
| 503, 500, 429, connection error, timeout retried | `test_temporary_failures_are_retried_then_succeed` (5 cases) |
| Backoff bounds per attempt, no sleep after last | `test_backoff_grows_exponentially_with_jitter` |
| Retry-After obeyed | `test_retry_after_header_is_respected` |
| 400/403/404 fail at once | `test_client_errors_fail_immediately_without_retry` |
| Token endpoint 503 retried | `test_token_endpoint_failure_is_retried_too` |
| User paging over recorded users | `test_list_users_pages_until_a_short_page` |
| Secret not in error text | `test_secret_is_not_in_the_error_message` |

## What would break if we removed...
- **`timeout=`**: one hung connection blocks the run indefinitely.
- **Jitter**: after a Keycloak restart, every client retries in lockstep.
- **The "only once" on 401**: an unauthorised client would loop through token
  fetches up to `max_attempts` and report a misleading "unavailable".
- **`trust_env = False`**: in environments with a corporate proxy configured,
  requests to `keycloak:8080` could be sent to the proxy and fail.
