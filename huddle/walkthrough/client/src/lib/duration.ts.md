# `client/src/lib/duration.ts`: `formatDuration`

Seconds to "m:ss", or "h:mm:ss" past an hour (75 → "1:15", 3725 → "1:02:05"). Negative or
fractional input is clamped and floored. Used by the in-call timer and the history.
`padStart(2, '0')` gives the leading zero ("1:05", not "1:5").
