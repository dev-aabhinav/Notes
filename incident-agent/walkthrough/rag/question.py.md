# `rag/question.py`

What do we actually ask the search? An incident is not a sentence. It is six alerts, twenty pieces of evidence and thousands of numbers. This file writes a short text from it: the alerts, plus what is *unusual*.

**Why not an LLM?** It would write a nicer question, but it costs money and time, gives a different result each time, and reads logs that an attacker can write to. Then a log line could decide which runbook is opened.

**`unusual_metric`** compares the latest value with the usual range.
- `quantiles(values, n=10)` gives nine borders that cut the sorted values into ten equal parts. We use the lowest and the highest border, so one odd value does not make itself normal.
- Twice as high, or half as low, counts as unusual. This is a simple rule, not statistics.
- **"no data any more"** is a finding too. When Keycloak dies, its metrics do not go to zero. They stop.
- It does not count for status codes: an error 500 that no longer occurs is good news.
- Fewer than ten values: no judgement.

**`ROUTINE`**: messages that appear at every start and mean nothing. *Without this list*, four of them pushed out everything else after each restart of Keycloak. The price: somebody must maintain it.

**`main_login_error`**: an error that has only just appeared has no "usual". So for failed logins we simply name the most frequent error. My first version left this out, and the question for a rotated client secret did not contain `invalid_client_credentials`, the best clue of all. I only noticed because I read the question for a real incident.

**`log_messages`**: only messages from the last five minutes count (`is_recent`). *Without this*, the question describes the problem before this one. I saw that in a real incident: a slow database was described with the errors of an outage four minutes earlier. An event line contains ten fields with IDs, and only its error is kept.

**`is_recent`** has one trap: the messages carry only a time of day. At 00:02, a message from 23:58 is four minutes old and not 24 hours in the future.

**`outstanding`** is asked only while logins are failing. One address with 90 failures and the next with 2 points to password guessing. Many with 1 each point to a stolen list. Neither the address nor the user name itself is included, because no runbook contains them.

**`MAX_LENGTH`**: the re-ranker reads 512 tokens, for the question and the text together. Without a limit, one long log line would push out everything else.
