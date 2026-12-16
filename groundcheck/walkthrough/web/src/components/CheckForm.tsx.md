# `web/src/components/CheckForm.tsx`: the check page's form and result

## What it is for
**Analogy.** The front counter's form: paste the draft, attach up to five clippings (or give a link for the runner to fetch), hand it over, watch the clock while the desk works, and get the memo back with a reference number.

## State
A **discriminated union** describes the request's life:
```ts
type State =
  | { status: "idle" }
  | { status: "loading"; started: number }
  | { status: "error"; error: ApiError }
  | { status: "done"; result: CheckResponse; answer: string; texts: string[] };
```
TypeScript knows that `state.result` exists only when `status === "done"`, so impossible combinations ("loading but with an error") cannot be written. This replaces three separate booleans (`isLoading`, `hasError`, `data`) that could contradict each other.

Other state: `answer`, `sources` (each `{mode: "text"|"url", text, url}`), a client-side `problem` message, and the elapsed seconds.

## Block by block
- **`validate(answer, sources)`** (exported and tested): the first problem in words. It runs before sending, for instant feedback; the API validates again.
- **`toRequestSource`**: sends only the active field. A text source never sends a stale URL that was typed earlier.
- **`ErrorBox`**: one message per error kind, plus advice:
  - rate limit and busy show the server's `Retry-After`;
  - network says how to start the API and links to the examples, which work without it.

  `role="alert"` makes screen readers announce it.
- **`loadExample(id)`**: fills the form from the gallery. The "Try an example" select does this, and so does `/?example=<id>` (read once in `useEffect` from `window.location`; this avoids `useSearchParams`, which would need a Suspense boundary).
- **The ticking clock**: a `useEffect` that runs only while loading. It sets an interval and **returns a cleanup** (`clearInterval`), so the timer stops when loading ends or the component unmounts. A forgotten cleanup is the classic React memory leak.
- **`submit`**: `preventDefault` (no page reload), validate, create an `AbortController`, set loading, `await checkAnswer`. On success it stores the result *and the answer and texts as they were sent*, so editing the form afterwards does not change the report on screen. If the user pressed Cancel, it returns to idle silently instead of showing an error.
- **The form**:
  - labels tied to inputs (`htmlFor`/`id`, `aria-label` for repeated fields);
  - a radio group per source;
  - a character counter;
  - "Add source" up to 5;
  - `aria-busy` while loading;
  - the submit button is disabled while loading (no double submits).
- **Result**: a share link (`/checks/<id>`, "kept for 30 days") and the `ReportView`.

## MERN comparison
The same controlled-input pattern as React forms in MERN (`value` plus `onChange`). The difference: no Redux or global state; the state is local because nothing else needs it.

## Tests (`CheckForm.test.tsx`)
Validation messages; request shape; network error UI; 503 with Retry-After.
