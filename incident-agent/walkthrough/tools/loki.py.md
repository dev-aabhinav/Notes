# `tools/loki.py`

Logs: the patient's own words. Useful, long, and not always true.

## The queries (LogQL)
- **`{service="keycloak", level!~"INFO|DEBUG"}`**: labels choose the stream. `!~` means "does not match". It also keeps lines **without** a level. That matters: when the kernel kills Keycloak, the start script prints "Killed", and that line has no level. *A search for `level="ERROR"` would miss the cause.*
- **`!= "LOGIN_ERROR"`**: leave out failed logins, which are counted separately.
- **`| json message="message"`**: read the line as JSON and take one field.
- **`| line_format "{{.message}}"`**: from here on, the line is only that field.
- **`` | regexp `username="(?P<username>[^"]*)"` ``**: cut out the user name and call it `username`. It becomes a label for this query only. As a permanent label, every user would create a new stream in Loki.
- **`count_over_time(...[$window])`**: how many lines in the period. `$window` is replaced by our code.
- **`topk(5, ...)`**: only the five largest.

**Two questions separate the attacks:** one account with 260 failures, or 290 different names with one or two each?

## `root_cause`
A Java error contains another error, which contains another one. The outer message is "Uncaught server error", which says nothing. The loop goes to the innermost: `java.net.SocketException: Connection reset`.

**`while inner := ...`**: the "walrus" operator stores a value and tests it at the same time.

## `collapse`
500 lines are too many for a person and for an LLM.

1. Replace IDs and numbers with `#`: "port 5432" and "port 5433" become the same pattern.
2. Count each pattern, and keep the first and last time and one real example.
3. Keep the 20 most common, newest first.

*Without step 1,* every line would be unique, because it contains an ID or a time.

**The price:** a message that appears once can be pushed out by 20 more common ones.

## `log_lines`
- **`direction: backward`** and **`limit`**: the newest 500 lines. In a flood, older ones are missing, and the summary says so.
- **Nanoseconds**: Loki counts time in billionths of a second, so we multiply by 1e9.

**Log lines are data, not orders.** Anyone who tries to log in can choose a user name and write into this evidence. M6 deals with that.
