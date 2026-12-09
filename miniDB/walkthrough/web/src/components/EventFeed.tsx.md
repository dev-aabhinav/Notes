# Walkthrough: `web/src/components/EventFeed.tsx` (M8)
The newest 120 events, newest first, each in plain words (`describe`, unit-tested): "leaf page 703 split, new
page 2061", "txn 152 committed", "SELECT ran in 1.54 ms". Event types get colours *and* their name as text. If the
server dropped events (a burst bigger than its 4,096-event ring), the count is shown. Each row's React `key` is the
event's sequence number, so React updates the list efficiently and never confuses two rows.
