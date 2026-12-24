# `app/investigate.py`

What happens after the ambulance has left. In M5, the agent takes over here.

1. Read when the incident was opened, and build the window.
2. Give the database connection back, **then** ask the other systems. *Otherwise* each investigation would hold a connection for up to ten seconds, and the pool has five.
3. Save everything, with one line in the timeline that names what was missing.

**`except Exception`** is usually bad style, because it hides errors. Here it is right: nobody waits for a background task, so an error would disappear silently. We log it, and the incident stays marked as not investigated.

**`time.monotonic()`**: a clock that never jumps.
