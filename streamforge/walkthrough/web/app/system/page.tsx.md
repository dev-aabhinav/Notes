# `web/app/system/page.tsx`

## What this file is for (plain English first)
The **lobby board** itself: the public `/system` page. Anyone can see how
busy the studio is right now (films waiting, being edited, editors in,
failed jobs) and recently (finished last hour, average wait, speed, CDN
hit rate), plus a chart of jobs finished per minute.

```mermaid
sequenceDiagram
    participant P as /system page
    participant A as GET /api/system
    P->>A: first load
    A-->>P: numbers + refreshMs 5000
    loop every max(5 s, refreshMs)
        alt tab visible
            P->>A: reload
            A-->>P: numbers (cached on the server)
        else tab hidden
            P-->>P: skip
        end
    end
```

## Concepts introduced here
- **Polling only while visible**: `document.visibilityState` stops a
  background tab from polling all day.
- **Server-led refresh**: the poll interval comes from the response.
- **Stat tiles grouped by time frame**: "Right now" vs "Recently", so a
  reader knows which numbers are live.
- **Every number has its window in its label** ("last hour", "24 h").
- **Explain the terms on the page**: what a job is, what processing time
  includes (not the queue wait).

## Block by block
- `SystemPage`: `useApi<SystemStats>("/system")`; an interval effect that
  calls `reload` when visible; the heading with "Updates every N s · as of
  HH:MM:SS UTC"; error message, skeleton, or `SystemView`.
- `SystemView`:
  - "Right now" (`data-testid="system-now"`): waiting (with "Longest wait"
    or "Queue is empty"), processing (with retries waiting), active workers
    ("1 of 2 job slots busy"), failed jobs.
  - "Recently" (`system-recent`): finished last hour (and failed), average
    queue wait, processing time per minute of video with the real-time
    comparison, CDN hit rate ("–" with the server's note).
  - `ColumnChart` of succeeded jobs per minute; failed ones are in the
    tooltip and the table; the last column is the current minute so far.
  - The explanatory note.
- Grids are 2 columns on a phone, 4 from `sm` up (checked: no sideways
  scrolling).

## Tests
`lib/system.test.ts` for the wording; `e2e/system-observability.mjs` for
the live page.

## What would break if removed
No public system page (brief §2.5).
