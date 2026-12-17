# `client/src/lib/time.ts`: "5 minutes ago"

`Intl.RelativeTimeFormat` is built into browsers and Node: `format(-5, 'minute')` → "5 minutes ago",
and with `numeric: 'auto'` → "yesterday" instead of "1 day ago". No date library needed.

`timeAgo` computes seconds between the date and now (negative for the past), walks the units from
largest to smallest, and uses the first unit that fits. Under a minute → "just now". Months and years
are approximate (30/365 days), fine for a social feed.

`now` is a parameter with a default, so a test can pass a fixed time instead of mocking `Date`.
