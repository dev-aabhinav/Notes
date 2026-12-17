# `client/src/test/setup.ts`: runs before every client test file

> Updated in M4: starts the MSW fake server and resets browser state between tests.

## Block by block
- `import '@testing-library/jest-dom/vitest'`: adds matchers like `toBeInTheDocument()`,
  `toHaveClass()`, `toBeDisabled()`.
- `beforeAll(() => server.listen({ onUnhandledFrame: 'error' }))`: start intercepting `fetch`. Any
  request with no handler **fails the test**, so a test can't accidentally pass while the app calls
  an endpoint nobody faked.
- `afterEach`:
  - `cleanup()`: unmount what the test rendered.
  - `server.resetHandlers()`: drop the overrides a test added with `server.use(...)`.
  - `localStorage.clear()` and remove the `dark` class: the theme test must not leak dark mode into
    the next test.
- `afterAll(() => server.close())`.

## A mistake caught while writing M4
MSW v3 renamed the option `onUnhandledRequest` to `onUnhandledFrame` (it now covers WebSocket
frames too). The old name was silently ignored, so unhandled requests only produced warnings.
TypeScript flagged the unknown property; after the rename, all tests still passed in strict mode.
Lesson: run `tsc` on test files too, not only on app code.
