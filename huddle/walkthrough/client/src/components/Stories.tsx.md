# `client/src/components/Stories.tsx`: story tray and full-screen viewer

## What it does
- **`StoryTray`**: the row of circles above the feed. "Add story" opens a file picker and uploads at
  once. Each friend's circle has a coloured ring if something is unseen, grey if all seen.
- **`StoryViewer`**: a full-screen dialog playing a group's stories 5 s each, then the next group.
  Tap right = next, tap left = previous, arrows and Escape on a keyboard. Owners see "Seen by N"
  (names on hover) and Delete.

## Concepts first used here

### Timers in effects, and why cleanup matters
```ts
useEffect(() => {
  const timer = setTimeout(onTimer, 5000);
  return () => clearTimeout(timer);
}, [groupIndex, storyIndex]);
```
Every time the story changes, the old timer is cancelled and a new 5 s one starts. Without the
cleanup, tapping "next" at 4.9 s would leave the old timer running; it fires 0.1 s later and skips a
story.

### Stale closures and `useEffectEvent` (React 19.2+)
A function created during a render "remembers" the state of that render (a **closure**). The keydown
listener is added once (`[]` deps); if it called `next()` directly, it would forever use the
`storyIndex` from the first render: pressing → twice would go to story 2 both times.

Options:
1. Add `storyIndex` to the effect's deps → remove and re-add the listener on every change (works, noisy).
2. **`useEffectEvent`**: wraps a function so effects can call it and it always sees the **latest**
   state, but it isn't a dependency and doesn't cause the effect to re-run. `onTimer` and `onKey` use it.

### Accessible modal basics
- `role="dialog"`, `aria-modal="true"`, `aria-label`: announced as a dialog with a name.
- Focus moves to the Close button when it opens, so keyboard users start inside the dialog.
- Escape closes. (Not done: a full focus trap that stops Tab from leaving the dialog, or returning
  focus to the circle afterwards. Acceptable gap, noted for M9 polish.)

### Lazy `useState` initialiser
`useState(() => findIndex(first unseen))` runs the function only on the first render. Opening a
friend's stories starts at the first one you haven't seen.

### `skip` on a query
`useGetStoryViewersQuery(id, { skip: !mine || !story })`: hooks can't be called conditionally, so
`skip` turns the request off when it isn't your story (the server would answer 403).

## Block by block
- Marking seen: an effect calls `markSeen(story.id)` when an unseen story of someone else is shown.
  `markStorySeen` patches the tray cache (see `storiesApi.ts.md`), so the ring turns grey without a
  refetch that could reorder groups under the viewer.
- Progress bars: one segment per story, filled up to the current one.
- `alt={story.caption || 'Story by ...'}`: here the image IS the content, so it gets a text
  alternative (unlike decorative avatars).
- Tap zones are transparent `<button>`s with labels, so they work by keyboard and screen reader.
- Delete closes the viewer; `deleteStory` invalidates `Stories` so the tray refetches.
- Upload: `accept` lists JPEG/PNG/WebP (stories don't accept GIF on the server). The caption is empty
  from the tray (a caption field is a possible later addition; the API supports it).

## Not tested automatically
The viewer's timer and keyboard handling were checked manually in the browser. A component test with
fake timers (`vi.useFakeTimers()`) would be the next test to add.
