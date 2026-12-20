# `pipeline/extract.py` (with `streams.py` and `keys.py`)

## What this file is for
Reads **every** event of one stream in a window from Keycloak, page by page,
without skipping or repeating any, and keeps every response for the raw
landing area. This is where ADR 0015's "page by time, not offset" lives.

**Analogy.** The guard hands over at most 100 lines at a time, sorted by
clock time, but lines written in the same millisecond come in a random order
each time you ask. So the clerk never says "give me lines 101-200" (that
might skip or repeat a line). Instead: "give me lines from 10:21:07.123
onwards". And when a batch ends in the middle of a millisecond, the clerk asks
for *all* lines of that millisecond at once, then continues from the next one.

```mermaid
sequenceDiagram
    participant EX as fetch_window
    participant KC as Keycloak
    EX->>KC: dateFrom=cursor, dateTo=end-1, asc, first=0, max=100
    KC-->>EX: 100 events, last at t=…567
    Note over EX: page full, so ties at t are possible
    EX->>KC: dateFrom=dateTo=…567, max=-1
    KC-->>EX: all 3 events at …567
    EX->>KC: dateFrom=…568, dateTo=end-1, max=100
    KC-->>EX: 42 events (short page): done
    Note over EX: events = union of all pages, unique by event key
```

## Concepts
- **Offset vs keyset (seek) pagination**: offset = "skip N rows"; keyset =
  "rows after this sort value". Keyset is stable when rows are inserted
  mid-read and doesn't depend on the order of equal sort values *if* you handle
  ties, which we do with the tie request.
- **Loop invariant / termination**: `cursor` strictly increases each loop
  (`t + 1 > cursor`, because every returned event has `time >= cursor`), and
  it is bounded by `end`, so the loop always ends.
- **`Protocol`**: `AdminApi` requires only `get_admin`. The real client and the
  test fake both satisfy it.
- **Defensive checks**: verify the external system kept its promises; fail
  loudly if not.

## `streams.py`
`Stream = Literal["user", "admin"]`, `STREAMS`, and `RESOURCE` (stream → API path
`events` / `admin-events`). A tiny module so `keys.py` and `extract.py` can both
import it without importing each other.

## `keys.py` (ADR 0017)
- `event_key(stream, event)`: `"user:<id>"` / `"admin:<id>"` if the event has a
  non-blank string id.
- Otherwise `"<stream>:sha256:<hex>"`: SHA-256 of a **canonical JSON**
  (`sort_keys=True`, fixed separators) of identifying fields plus `details`
  (and, for admin events, `authDetails` and `representation`). Canonical JSON
  matters: `{"a":1,"b":2}` and `{"b":2,"a":1}` are the same data and must hash
  the same.
- `is_hash_key`: lets later steps count events keyed by hash.
- **Collision risk** (in the docstring and ADR): UUID ids, negligible; hash keys
  can merge two genuinely identical-looking events (same ms, user, session, IP,
  details), an undercount, unlikely because details carry unique token ids.

## Block by block (`extract.py`)
- **`ExtractError`**: Keycloak broke an assumption; stop the run.
- **`Page`** (frozen dataclass): stream, `kind` (`page`/`tie`), `number`,
  `params` sent, `events` received, `fetched_at` (a `default_factory` so each
  page gets its own timestamp at creation; a plain default would be evaluated
  once and shared).
- **`_get_checked(api, stream, params)`**: fetch, then check: it's a list;
  every row has an integer `time` within `[dateFrom, dateTo]`; times ascend.
  *Why check what Keycloak promised?* If a future version changed the default
  order or the filter semantics, this turns silent data loss into an immediate,
  explained failure.
- **`fetch_window(api, stream, window, page_size)`**:
  - `last_ms = window.end_ms - 1`: our end is exclusive, Keycloak's `dateTo`
    inclusive.
  - Loop: request a page from `cursor`; append it; short page → done.
  - Full page: `tie_ms` = time of its last row; request every event at exactly
    `tie_ms` with `max=-1`; append it as a `tie` page; `cursor = tie_ms + 1`.
  - Why fetch the tie group instead of continuing from `tie_ms`? Continuing
    from `tie_ms` with offset 0 would return the same full page again if more
    than `page_size` events share that millisecond: an infinite loop.
- **`events_from_pages(pages)`**: union of all events, the first occurrence per
  **event key** (`dict.setdefault`), sorted by `(time, key)` for a
  deterministic order. The same function is used for replay from raw, so
  replay and live extraction can never disagree.

## Edge cases and tests (`tests/unit/test_extract.py`)
Data: 600 real recorded events served by `FakeKeycloak`, which applies
Keycloak's exact rules and can **shuffle tie order on every request**.

| Case | Test |
|---|---|
| Page sizes 1, 2, 7, 100, 1000: each event exactly once | `test_every_event_is_read_exactly_once_for_any_page_size` |
| `[start, end)` bounds; `dateTo` sent as `end - 1` | `test_window_bounds_are_start_inclusive_end_exclusive` |
| Tie "storms" of 5-60 events in one ms, larger than the page | `test_ties_across_page_boundaries_are_never_lost_or_repeated` |
| **Naive offset paging loses events; ours doesn't** (same data, 10 seeds) | `test_naive_offset_paging_loses_events_when_ties_reorder` |
| Exact request sequence: page, tie, cursor = t+1 | `test_a_full_page_triggers_one_tie_request_and_the_cursor_moves_past_it` |
| Empty window | `test_empty_window_is_one_request_and_no_events` |
| Admin stream uses `admin-events` | `test_admin_stream_uses_the_admin_events_resource` |
| Out-of-range, unsorted, missing time, non-list → `ExtractError` | `test_responses_that_break_the_api_contract_stop_the_extract` |
| Dedupe across page + tie | `test_events_from_pages_dedupes_by_key_and_sorts_by_time` |
| Id-less event seen twice → kept once (hash key) | `test_events_without_id_are_kept_once_by_hash_key` |

Integration (`test_extract_pipeline.py`): against the real Keycloak, page sizes
7 and 100 give exactly the same ids as one unpaged read of the same closed
6-hour window.

## What would break if we removed...
- **The tie request**: offset-free paging would loop forever when more than
  `page_size` events share a millisecond, or (continuing from `t+1` without
  it) skip the unseen events at `t`.
- **`end_ms - 1`**: an event at exactly the boundary millisecond would be read
  by two runs. Dedupe hides it, but the window would no longer be exact.
- **Dedupe by key**: tie rows appear twice (on the full page and in the tie
  page), so counts would be inflated before loading.
