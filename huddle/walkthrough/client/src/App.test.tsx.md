# `client/src/App.test.tsx`: component tests for the placeholder page

## Concepts first used here

- **Testing Library:** `render(<App />)` mounts the component into a fake DOM (jsdom); `screen`
  queries it **the way a user would**: by role and visible text, not by CSS classes. Tests that
  query like users survive refactors of markup.
- `getByRole('heading', { name: 'Huddle' })` finds an `<h1>`–`<h6>` with that accessible name; throws if missing.
- `findByText('up')` is **async**: it retries until the text appears (default up to 1 s), because
  the status changes only after the fetch promise resolves.
- `vi.stubGlobal('fetch', vi.fn()...)` replaces the global `fetch` with a mock; `vi.unstubAllGlobals()`
  restores it after each test so tests can't affect each other.
- `mockResolvedValue(new Response('{}', { status: 200 }))` makes the mock return a real `Response` object.

## Tests

1. **API up:** heading is present; "up" appears; `fetch` was called with `'/api/health'` and some options
   (`expect.anything()` matches the `{ signal }` object).
2. **API down:** fetch rejects with `TypeError` (what browsers throw on network failure), so "down" appears.
