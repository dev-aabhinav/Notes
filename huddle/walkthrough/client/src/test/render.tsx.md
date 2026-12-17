# `client/src/test/render.tsx`: render the whole app at a URL

`renderApp(url)` builds a **fresh store** (`makeStore()`) and a **memory router** starting at `url`,
renders `<App store router>`, and returns Testing Library's helpers plus `store` and `router`.

- Memory router: the URL lives in memory, not in a browser address bar; tests can start at `/settings`
  and read `router.state.location.pathname` to assert redirects.
- Fresh store per test: no cache or session leaks between tests.

Because it renders the real `App` and `routes`, tests cover guards, layouts and pages together.

## Updated in M5
`renderApp` also creates a `FakeSocket` and `createRealtime(store, () => socket.asSocket())`, passes
the realtime object to `App`, and returns `socket` and `realtime` so tests can play the server.

## Updated in M6

`renderApp` builds a call manager with `fakeCallDeps()` and returns `calls` and `webrtc` (the
fakes' peers and streams) so tests can play the network.
