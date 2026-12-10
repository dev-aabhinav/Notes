# `web/components/UploadStudio.tsx`

## What this file is for
The upload screen: a drop zone, a progress bar with speed and time left,
Pause / Resume / Cancel buttons, and a list of unfinished uploads. **It
contains no upload logic**: it creates an `Uploader` and renders its
`UploadSnapshot`. Keeping logic out of components makes the logic testable
and the component simple.

## React concepts introduced here
- **`useRef`**: a box whose `.current` survives re-renders **without**
  causing one. Used for the `Uploader` instance and the last speed sample:
  values we need to keep, but whose changes should not redraw the screen.
- **`useEffect(fn, [])`**: run `fn` after the first render (empty dependency
  list = once). The returned function is the **cleanup**, run when the
  component unmounts: `return () => clearInterval(id)` stops the timer.
  Without cleanup, leaving the page would leave a timer running forever (a leak).

## Blocks
- `LIMITS`: mirrors the server defaults for instant feedback; the server
  re-checks.
- `stateLabel`: `Record<UploadSnapshot["state"], string>`, a TypeScript
  **mapped/indexed type**: an object with exactly one label per state. Add
  a state to `UploadState` and forget its label → compile error.
- **On mount**: `GET /api/uploads` to list unfinished uploads ("choose the same
  file again to resume"). Errors are ignored: it is a convenience.
- **Speed**: every second, compare bytes now vs. a second ago → bytes/s;
  time left = remaining ÷ speed. Rough, but honest (it is measured, not
  guessed) and only shown while uploading.
- **`pick(file)`**: content type from the extension → read the duration
  (may fail → `NaN`) → `checkFile` → create the `Uploader` with `setSnap` as
  its `onChange` → `start()`. If this file was partly uploaded before, the
  uploader finds it via `localStorage` and resumes.
- **Drag and drop**: `onDragOver` must call `preventDefault()` or the browser
  will not allow a drop; `onDrop` must call it too or the browser navigates
  to the file. `e.dataTransfer.files[0]` is the dropped file.
- **The hidden `<input type="file">`** inside the `<label>`: clicking anywhere
  on the label opens the file picker. `sr-only` hides it visually but keeps
  it accessible. `e.target.value = ""` after picking lets you pick the same
  file again (otherwise `onChange` would not fire).
- **Progress bar**: `role="progressbar"` with `aria-valuenow` for screen
  readers; the inner div's width is the percentage.
- **Buttons per state**: Pause only while uploading; Resume when paused,
  offline or failed; Cancel unless done or aborted.
- `data-testid` attributes: stable hooks for the Playwright script, so tests
  do not break when wording or styling changes.
- `aria-live="polite"`: screen readers announce state changes.

## M6 changes
- An optional **title** input (the file name is used if empty; editable
  later), passed to the `Uploader`, disabled during an upload.
- After the upload is done it shows a "Processing" box with the live
  `PipelineView` for that video and a Details link. The director watches
  the footage go straight into editing without leaving the page.
- `onUploaded(videoId)` is called once per finished upload (a ref
  remembers which id was reported, because the effect can run more than
  once for the same snapshot).
