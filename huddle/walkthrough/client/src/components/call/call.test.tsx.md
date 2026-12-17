# `client/src/components/call/call.test.tsx`: the call UI

4 tests rendering the real app (`renderApp`) with MSW for REST, the fake socket and the fake WebRTC.
- An incoming call rings on whatever page is open; Accept opens the call screen; once the fake
  peer reports `connected` the status shows "Connected"; Mute toggles to Unmute; Hang up ends it.
- Decline removes the ringing card and tells the server.
- The 🎥 button in a chat header starts a video call with that friend (checks the invite payload).
- The calls page lists history, with the missed call in red.
Elements are found by role and accessible name, the way a user (or screen reader) finds them.
