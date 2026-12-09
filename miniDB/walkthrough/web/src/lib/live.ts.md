# Walkthrough: `web/src/lib/live.ts` (M8, ADR 0036)

**Library analogy.** One radio in the building tuned to the loudspeaker (the SSE stream). A clerk writes down
every announcement on a rolling sheet (last 300 events) and copies the tally board every quarter second into a
notebook that keeps only the last minute. Anyone who wants to know "how busy were we in the last 5 seconds"
subtracts two notebook pages.

```mermaid
flowchart LR
    ES["EventSource /api/events"] -->|"tick every 250 ms"| AT["applyTick (pure)"]
    AT --> ST["state: metrics, history 60 s, events 300, missed"]
    ST -->|"useSyncExternalStore"| C1["Header"]
    ST --> C2["EventFeed"]
    ST --> C3["BufferPool chart"]
    ES -->|"batch of events"| L["onEvents listeners: Tree, BufferPool"]
```

- **One connection per page**, created lazily by the first subscriber (`connect`), never closed: every tab uses it.
- `applyTick` (pure): appends the sample, drops samples older than 60 s, keeps the last 300 events, adds `missed`.
- `ratesBetween(a, b)` (pure): counter differences divided by time. **A counter that went down means the server
  restarted** (counters start at 0 again): the new value is the difference. Without that, the first rates after a
  restart would be hugely negative.
- `sampleBefore(history, s)`: the sample about `s` seconds ago, for "last 5 seconds" rates.
- `useLive()`: React's `useSyncExternalStore` subscribes a component to an outside store and re-renders it on
  change. The snapshot function returns the same object until a tick replaces it (required: returning a fresh
  object each time would re-render forever).
- `onEvents(listener)`: for components that react to specific events (the tree refetching after a split).
- `onerror`: `EventSource` retries by itself; we only show "connecting…".

## Tests (`live.test.ts`)
Rates and hit rate; no hit rate without requests; a restart (counter going down); `sampleBefore` including the
fallback; `applyTick` caps events at 300 and drops old history.

## React features first used here
- **Hooks**: functions starting with `use` that give a component state or subscriptions. `useSyncExternalStore`
  is the hook for state that lives outside React.
