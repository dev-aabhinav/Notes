# `client/src/test/setup.ts`: runs before every client test file

- `import '@testing-library/jest-dom/vitest'` adds DOM matchers to `expect`, e.g. `toBeInTheDocument()`.
- `afterEach(() => cleanup())` unmounts everything rendered in a test, so the next test starts with
  an empty document. Without it, two tests rendering `<App />` would find two headings.

Registered in `vite.config.ts` under `test.setupFiles`.
