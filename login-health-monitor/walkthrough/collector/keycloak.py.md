# `collector/keycloak.py`

## What this file is for
Fetches events page by page. **Hostel:** the clerk walks to the gate, shows a pass, and copies the register one page at a time.

## Block by block

**`_auth_header`**: gets an access token with the client's ID and secret (the "client credentials" flow) and reuses it.
- It renews 30 seconds early, so the token cannot expire while a request is travelling.
- `time.monotonic()` is a stopwatch, not a clock. A clock can jump when it is corrected; a stopwatch cannot.

**`read`** is a **generator**: `yield` hands over events one at a time, and the caller does not need to know about pages.
- `dateFrom` / `dateTo`: milliseconds, both ends included. I verified that on the running version.
- **`dateTo` is fixed** for the whole read, so the range does not grow while we page.
- **`direction: asc`**, oldest first. *With newest first*, each new event would push the others down a place and items would move between pages while we read.
- A page with fewer than 500 items is the last one. If the total is an exact multiple of 500, one extra empty page is read; that is harmless, and tested.

**`raise_for_status()`**: turns an HTTP error into an exception. *If removed:* an error message would be treated as a list of events.
