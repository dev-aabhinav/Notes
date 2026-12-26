# The web UI (`web/`)

You do not need to become a frontend developer. You need to explain what each file is for and the five ideas below.

## New words
- **React:** a library for pages that change. You describe how the page looks for some data. When the data changes, React changes the page.
- **Component:** a function that returns a piece of a page, for example `EvidenceCard`.
- **State (`useState`):** what a component remembers, for example which evidence is open.
- **Props:** what a component is given by its parent.
- **TypeScript:** JavaScript with types. A wrong field name is found before the program runs.
- **Vite:** starts the pages while you develop and builds the finished files.
- **Tailwind:** styles written as short class names, such as `text-sm`.
- **Single-page app:** the browser loads one page, and JavaScript exchanges its content.

## The files
| File | What it does |
|---|---|
| `src/App.tsx` | The menu, and which page is shown |
| `src/api.ts` | All types and all requests to the service |
| `src/useLoaded.ts` | Loads data, and again every few seconds |
| `src/IncidentList.tsx`, `src/IncidentPage.tsx` | The list, and one incident |
| `src/DiagnosisCard.tsx` | The diagnosis with its claims, and the recommendation |
| `src/EvidenceCard.tsx`, `src/ResolveCard.tsx` | The evidence, and the form to close an incident |
| `src/Library.tsx` | Runbooks and past incidents, and the editor |
| `src/parts.tsx` | Small parts that several pages use |
| `src/example.json` | One complete incident for the tests |
| `src/App.test.tsx` | Eight tests that click through the pages |

## Five ideas

**1. From claim to evidence.** A claim shows buttons such as `E1`. A click opens this evidence with the exact query. This is the whole project in one click: do not believe the sentence, look at the test result. Removed claims are crossed out, with the reason.

**2. The page after the `#`.** `/incidents/7` is already an address of the API. The pages use `/#/incidents/7`. The browser never sends the part after `#`, so the two cannot collide. *Without this*, you would sometimes see raw JSON where you expect a page.

**3. Old answers (`useLoaded.ts`).** You open incident 7 and quickly change to 8. The answer for 7 arrives late. *Without `let current = true`*, it would replace 8, and you would read the wrong patient's file. When the page changes, `current` becomes false, and late answers are ignored.

**4. Text stays text.** React shows `<script>` as letters and never runs it. This matters here because everything on the page can come from a log. An attack that gets a script into a page is called **XSS**. A test puts HTML into a log line.

**5. Two languages, one example.** Python sends the data, and TypeScript reads it. If somebody renames a field on one side, the page would show nothing, without an error. `example.json` is checked by both: TypeScript refuses to build, or a Python test fails.

## Details worth knowing
- **`key={data.id + data.updated_at}`** in the editor: a new key makes React throw the old editor away. So after saving, you see the text that is really stored.
- **The editor is locked while saving.** My first version was not. My test in a real browser typed in the short moment between saving and loading, and the words were lost.
- **`src/ResolveCard.tsx`** fills in "What happened" from the alerts. The real cause is empty, because only you know it.
- **Checking again every 3 seconds** (**polling**) is simple and fine for a few people. A live connection (WebSocket) would be quicker and more work.
