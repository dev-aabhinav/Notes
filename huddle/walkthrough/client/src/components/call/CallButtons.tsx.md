# `client/src/components/call/CallButtons.tsx`: 📞 and 🎥

## What this file is for
Two icon buttons that start a voice or video call with a friend. Used in the chat header and on
the calls page (call back).

## Concepts
- **Accessible names on icon buttons**: an emoji alone is read out as "telephone receiver", so
  each button has `aria-label="Voice call Bob"`; `title` gives sighted users a tooltip.
- **Disabled during a call**: a selector returns `true` while a call exists and isn't `ended`,
  matching the manager's own "one call at a time" rule, so the button can't promise something
  that would be ignored.
- `void calls.start(...)`: `start` is async; `void` says "intentionally not awaited" (the overlay
  shows progress).

## What would break if removed
- The labels: screen readers and tests can't tell the two buttons apart.
