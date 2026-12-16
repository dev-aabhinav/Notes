# `groundcheck/fetch.py`: fetching a pasted URL, politely and safely

## What this file is for
**Analogy.** The runner who fetches an archive copy of a page. The runner:
- says who they are;
- reads the site's house rules (robots.txt) first;
- takes one page at a time;
- gives up on slow or huge pages;
- never goes back to the same site more than once every 2 seconds;
- refuses to walk into the newsroom's own back office (internal addresses).

**Technical.** `Fetcher().fetch(url)` returns a `FetchResult(url, ok, text, title, error)`. It **never raises**: a failed fetch comes back with an error in plain words, and the check carries on with the other sources (ADR 0031). Only URLs the user pasted are fetched. Nothing is crawled, and no links are followed.

```mermaid
flowchart TD
    U[URL] --> S{"http(s) and has a host?"}
    S -- no --> E1[error]
    S -- yes --> P{"public address?"}
    P -- no --> E2["error: not public (SSRF guard)"]
    P -- yes --> R{"robots.txt allows?<br/>(cached per site)"}
    R -- no --> E3[error: robots.txt]
    R -- yes --> W["wait for this host's slot (2 s apart)"]
    W --> G["GET: 10 s timeout, read at most 2 MB + 1"]
    G --> C{"200, ≤ 2 MB, html/plain, some text?"}
    C -- no --> E4[error with reason]
    C -- yes --> T["visible text + title, capped at 50,000 chars"]
```

## Concepts

### robots.txt
A file at a site's root that tells automated clients which paths they may fetch (RFC 9309). We check it before every page, cached per site:
- **200**: parse the rules.
- **401 or 403**: treat as "disallow everything", as the RFC says.
- **404 or other**: no rules, everything allowed.

Our `USER_AGENT` is `GroundCheckBot/<version> (grounding checker; fetches only user-supplied URLs)`. It is honest, contains no personal details, and site owners can block it by name.

### SSRF (server-side request forgery)
If a server fetches any URL it is given, an attacker can paste `http://169.254.169.254/` (the cloud metadata service) or `http://localhost:6379` and make *our* server read internal things. `is_public_host` resolves the name and requires **every** address to be `is_global`. Redirects are checked the same way (`_SafeRedirects`), otherwise a public page could redirect to an internal one. **Known gap:** DNS can change between the check and the fetch ("DNS rebinding"). The second line of defence is the hosting network's outbound rules (noted for M9).

### Per-host spacing without a global lock held during sleep
`_wait_turn` *reserves* the next free slot for a host while holding the lock (`slot = max(now, last + 2 s)`), then sleeps **outside** the lock. Two threads fetching the same host get slots 2 s apart. Threads fetching different hosts never wait on each other.

## Block by block
- **Constants**: 10 s timeout, 2 MB cap (answers cite articles, not archives), 50,000-character text cap (matches the API's source limit).
- **`Opener` type**: `(url, timeout, max_bytes) -> (status, content_type, body)`. It is injected, so tests pass a fake and **never touch the network**. `clock` and `sleep` are injectable too, so the spacing test runs instantly.
- **`_TextExtractor`** (standard-library `HTMLParser`):
  - skips script, style, nav, footer, form and similar non-content tags;
  - adds line breaks at block tags, so sentences from different paragraphs are not glued together;
  - collects the `<title>`.

  We chose not to add an extraction library: fewer dependencies, and good enough for M6. Quality is not measured yet.
- **`_urllib_open`**:
  - reads `max_bytes + 1` bytes, so "exactly 2 MB" and "more than 2 MB" can be told apart without downloading everything;
  - `HTTPError` becomes a status code, not an exception.
- **`fetch`**: the checks happen in the order of the diagram, and every failure has its own sentence. These sentences reach the user as `fetch_error` and in the `unreadable_source` fix.

## Interview line
"We only fetch what the user pastes, we read robots.txt first, we space requests 2 seconds per host, and we refuse internal addresses, redirects included, to prevent SSRF."

## Tests (`tests/test_fetch_and_cache.py`)
- HTML to text;
- robots.txt read once and then the page;
- disallow, and a 403 robots.txt, respected;
- every rejection explains itself;
- internal hosts refused **without any request made**;
- same-host requests spaced (with a fake clock).
