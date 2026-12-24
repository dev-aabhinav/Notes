# `tools/evidence.py`

The forms the nurse fills in. Every source uses the same form, whether it is Prometheus, Loki or Keycloak.

## `Window`
The period to look at: an end and a length in minutes.

- **The end is when the incident was opened, not "now".** If the service crashes and repeats the investigation twenty minutes later, it still looks at the right period. *With "now",* it would look at a system that may already be healthy.
- **`@property`**: a value that is calculated but read like a normal field: `window.start`, without brackets.

## `Finding`, `Check`, `Evidence`
- **`Check`** is a question: source, title, query, and a function that asks it.
- **`Finding`** is the answer: `summary` (short text for the reader) and `data` (the numbers behind it).
- **`Evidence`** is the answer in the patient file: with a number, a time, and possibly an error.

**`Callable[[Window], Coroutine[Any, Any, Finding]]`** means "an async function that takes a window and gives a Finding". A **coroutine** is what an `async` function returns: work that starts when it is awaited. Because all checks have the same shape, the code that runs them does not need to know what they ask.

**`ref`**: E1, E2 and so on. In M5, the diagnosis must cite these numbers. *Without them,* nobody could check a claim.

**`frozen=True`**: evidence cannot be changed after it was collected.
