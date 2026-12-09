# Walkthrough: `web/src/components/Header.tsx` (M8)
Name, connection state ("live" / "connecting…"), and five numbers over the **last 5 seconds**: API queries/s,
commits/s, pool hit rate, log bytes/s, visitors. Rates are `ratesBetween(sampleBefore(history, 5), newest)`.
"API queries" counts statements from consoles only; the load test's statements show up as commits (the label was
"queries" until the screenshots showed 0/s during an 11,000-statements/s load test).
