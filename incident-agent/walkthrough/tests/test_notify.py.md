# `tests/test_notify.py`

**`FakeTelegram`** is a small server on your computer that answers like Telegram. So we see exactly what would be sent, and can decide how it fails. It does *not* prove that the real Telegram accepts the message. Only a real bot can show that.

- **`test_errors_never_show_the_token`** collects everything that was logged, at the most talkative level, and looks for the token.
- **`test_nothing_from_a_log_can_be_clicked`**: addresses and names lose their link, and numbers stay readable.
- **`test_a_message_always_fits_and_keeps_its_link`**: the longest possible message.

The new tests in `tests/integration/`:
- The chat is down, and the incident is still complete.
- A resolved incident is found by the next one.
- "Do not learn from this" really saves nothing.
- A broken runbook is refused, and the old one stays.
