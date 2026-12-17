# `client/src/components/ui.tsx`: small shared pieces

## Components
- **`ErrorText`**: accepts an RTK Query error or a string, prints one sentence via `errorMessage`.
  `role="alert"` makes screen readers announce it the moment it appears (a sighted user sees the red
  text; a blind user would otherwise never know the submit failed). Tests find errors by this role.
- **`Spinner`**: `role="status"` + a visually hidden label (`sr-only`), so "Loading" is announced
  without being shown.
- **`LoadMore`**: the button for cursor pagination; hidden when `hasMore` is false, disabled while
  loading. A button rather than infinite scroll: simpler, works with keyboard, testable. Infinite
  scroll (IntersectionObserver) can be added later on top of the same `fetchNextPage`.
- **`EmptyState`**: consistent "nothing here yet" text.

### Concept: `sr-only`
Tailwind class that hides content visually but keeps it in the accessibility tree.
