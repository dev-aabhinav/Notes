# `web/src/components/SourceCard.tsx`

**Analogy.** The archive card stapled to each cutting, with every line of the scoring receipt, plus a red flag if the editor listed it among the weakest pages.

**Technical.**
- **Header**: `[id] title or URL`, and a pill reading `level · score/100 · site type`. The pill's `title` repeats "describes the kind of source, not whether it is right".
- **Links** to the source open with `rel="noopener noreferrer nofollow"`:
  - `noopener`: the opened page cannot control ours through `window.opener`;
  - `noreferrer`: our URL is not sent to the source;
  - `nofollow`: search engines are told we do not endorse it.

  These are user-supplied URLs, so they get all three.
- **Fetch error** in amber with ⚠ (unreadable page), and the weak-source reasons with ▲. Again, icon plus words.
- **Cited by / supports** in on-page claim numbers (via `claimNumber`).
- **`<details>` "How the score N was reached"**: a table of `signal | points | detail`, the same lines the API returns. Native `<details>` gives an accessible collapse with no JavaScript.
- **Source text** (gallery only), collapsed and scrollable (`max-h-64 overflow-y-auto`).
