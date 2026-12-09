# Walkthrough: `web/src/lib/format.ts` (M8)

Small pure formatters: thousands separators (`en-US` fixed, so tests do not depend on the machine's locale),
bytes (B / KB / MB / GB), microseconds (µs below 1 ms), percentages (`–` for "no data"), rates (`15.3k/s`).
Tested in `format.test.ts`, which also covers the console's caret and the event descriptions.
