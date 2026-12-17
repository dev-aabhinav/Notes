# `client/src/components/call/CallOverlay.tsx`: the call screens

## What this file is for
Draws whatever the current call needs, on top of any page: a small "X is calling" card with
Accept/Decline, or a full-screen call view (remote video or avatar, my own small mirrored video,
status line, mute/camera/hang-up buttons), or the "Call ended" message. Rendered once in
`Layout`, so a call rings on every page.

## Concepts first used here

### `srcObject` needs an effect
A `<video>` shows a `MediaStream` through the DOM property `video.srcObject`, which can't be set
as a JSX attribute (only strings and numbers become attributes). `StreamVideo` keeps a `ref` and
sets `ref.current.srcObject = stream` in an effect whenever the stream changes.

### `autoPlay`, `playsInline`, `muted`
`autoPlay` starts playback as soon as data arrives. `playsInline` stops iPhones from forcing
video to full screen. My own preview is `muted` (or I'd hear myself) and mirrored with
`-scale-x-100`, because people expect a mirror image of themselves. An audio call still renders
a hidden media element with the remote stream, otherwise the other person's voice has nowhere to play.

### Accessibility roles for a call
- The ringing card is `role="alertdialog"` named "Incoming call from X": screen readers announce
  it as something that needs a response.
- The call screen is `role="dialog"` named "Call with X".
- The status line is `role="status"`, a polite live region: "Connected · 0:12" changes are read
  out without stealing focus.
- Mute and camera buttons use `aria-pressed` (toggle buttons).
These roles are also what the unit tests and the Playwright tests use to find things.

### A timer that only ticks while needed
`useElapsed(connectedAt)` sets a one-second interval only once the call has connected, and
computes seconds from `connectedAt`, so a re-render or a dropped tick never makes the timer drift.

### Changing the tab title
While a call is ringing in, the effect sets `document.title` to "📞 X is calling" and the cleanup
puts the original back, so a call is noticed in a background tab.

## Block by block
- **`StreamVideo`**, **`useElapsed`**, **`statusText`** ("Calling…", "Incoming video call",
  "Connecting…", "Connected · m:ss", or the ended message).
- **`CallOverlay`**: reads the call from Redux and the streams from `useCallMedia`; returns
  nothing without a call; the incoming ringing card; otherwise the full screen: remote video once
  connected (else avatar), the local preview while live, the controls (mute and camera only after
  ringing; "Cancel" vs "Hang up"), and a Close button once ended.

## What would break if removed
- The hidden audio element: voice calls would be silent.
- `muted` on the preview: echo and feedback.
- The roles: screen-reader users wouldn't hear that someone is calling; the tests couldn't find the UI.
