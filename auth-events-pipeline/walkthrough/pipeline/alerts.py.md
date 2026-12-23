# `pipeline/alerts.py`

## What this file is for
It turns "a task failed for the last time" into an alert: always a log line,
and, if a webhook URL is configured, a chat message.

**Analogy.** When the clerk gives up after three tries, the gate office rings
the warden's phone (the webhook) and writes the reason in the incident book
(the log). If the phone line is dead, the clerk does not faint: the incident
book entry is still there.

```mermaid
flowchart LR
    AF["Airflow: task failed,<br/>no retries left"] --> CB["dags/_shared.alert_on_failure(context)"]
    CB --> F["Failure(dag_id, task_id, run_id,<br/>try_number, error, log_url)"]
    F --> FA["format_alert → text"]
    FA --> SA["send_alert(text, webhook_url)"]
    SA --> LOG["log.error('ALERT ...') always"]
    SA -->|"webhook set"| POST["POST {'text': ...}<br/>timeout 10 s"]
    POST -->|"any error"| SW["log the error TYPE only, return False"]
```

## Concepts met here for the first time
- **Callback.** A function you hand to a framework to call later. Airflow's
  `on_failure_callback` is called once a task has failed and has **no retries
  left**. Retries have their own `on_retry_callback`, which is not used here,
  so a blip that a retry fixes does not page anyone.
- **Incoming webhook.** A secret URL that accepts a POST and shows the body in
  a chat channel. Slack's format is `{"text": "..."}`; many tools accept it.
  The URL *is* the credential.
- **Dependency injection.** `post` is a parameter (default `requests.post`), so
  tests pass a fake and nothing touches the network.

## Block by block
- **Docstring rules.** An alert must never raise, and the URL is a secret.
  These two rules shape every line below.
- **`WEBHOOK_TIMEOUT_SECONDS = 10`.** Without a timeout, `requests` can wait
  for ever on a silent server, and the callback would hang. *If removed:* a
  stuck webhook keeps a worker slot busy.
- **`MAX_ERROR_CHARS = 500`.** One giant exception message (say, a full SQL
  statement) should not flood the channel.
- **`Failure` dataclass.** These are exactly the facts the message needs. It
  is frozen, so it can't be changed after it is built. The callback builds it
  from Airflow's context, and the tests build it directly.
- **`format_alert`.** This builds 3–4 lines: `dag.task`, the run and its try
  number, the error (cut with `...` past 500 characters), and the log link if
  known. The try number shows the alert came after the retries, not on the
  first blip.
- **`send_alert`.**
  1. `log.error("ALERT %s", text)` comes first, unconditionally. Even with no
     webhook, the alert is in the task log and greppable.
  2. No URL means return `False`.
  3. `post(url, json=..., timeout=...)`, then `raise_for_status()` (any 4xx
     or 5xx counts as failure).
  4. `except Exception` is deliberately broad. It logs only
     `type(error).__name__`, because the *message* of a requests error often
     contains the URL, and the URL is the secret.
  - *If the `except` were removed:* a webhook outage would raise inside the
    callback, and Airflow would log a callback error that buries the real
    failure.

## Edge cases and the tests that cover them
| Case | Expected | Test |
|---|---|---|
| Message content | Names DAG.task, run, try, error, logs link | `test_format_alert_names_task_run_try_error_and_logs` |
| Huge error text | Cut to 500 characters ending in `...` | `test_format_alert_truncates_huge_errors` |
| No webhook | Only the log line; no POST | `test_send_alert_without_webhook_only_logs` |
| Webhook set | One POST, JSON `{"text": ...}`, a timeout | `test_send_alert_posts_json_text_with_a_timeout` |
| Webhook returns 500, or the connection fails | Returns False, never raises, the URL never appears in logs | `test_send_alert_never_raises_and_never_logs_the_url` (2 cases; the fake error message contains the URL on purpose) |

In the real stack (2026-12-23), Keycloak was stopped. The run failed 3 times,
and after the 4th try a throwaway webhook container received the alert. See
the M5 summary for the exact message.

## What I'd say in an interview
"Alerts fire only after retries are exhausted, so they mean 'a human should
look'. The alert is always logged, and optionally posted to a webhook with a
timeout. The alert path can never raise or leak the webhook URL, because a
broken alert must not hide the original failure."
