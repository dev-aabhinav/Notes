# Walkthrough: `server/include/minidb_server/api.h` (M7, ADRs 0004, 0005, 0034)

**Library analogy.** The front desk. Visitors hand in requests (HTTP); the desk checks their wristband,
makes sure they are not asking too fast, passes SQL to their personal clerk, and lets anyone look through
the glass at the shelves (tree), the reading desk (buffer pool) and the register (log). A loudspeaker
announces notable events four times a second to everyone listening (SSE).

- Lines 3-21: the endpoint list and the rules (413, 401, 429, 409, 503), mirrored in `docs/API.md`.
- `ApiOptions` (line 41): CORS origin, whether to trust `X-Forwarded-For`, body limit, stream cap, tick
  interval, thread count. Tests shrink the stream cap to 2 and the tick to 50 ms.
- `ApiServer`:
  - `Bind(host, 0)` binds to any free port and returns it: tests never collide on a fixed port.
  - `Serve()` blocks until `Stop()`. `main` and the tests run it on their own thread.
  - `OpenEventStreams()`: for the test that checks streams give their slot back.
  - `stopping_` (atomic): tells open event streams to end at their next tick.

## C++ features first used here
- **Forward declarations** (`namespace httplib { class Server; struct Request; struct Response; }`):
  the header only mentions pointers/references to these types, so it does not need httplib's definition.
  Only `api.cpp` includes `<httplib.h>` (about 10,000 lines). Every other file that includes `api.h` compiles
  faster and cannot accidentally depend on httplib. `std::unique_ptr<httplib::Server> http_` works with an
  incomplete type as long as the destructor is defined in the `.cpp`, where the type is complete; that is why
  `~ApiServer()` is declared here and defined in `api.cpp`.

## M8 changes
- New endpoints in the list: `GET /api/tree/path`, `POST /api/loadtest`, `GET /api/loadtest`.
- The constructor takes a `LoadTest*` (may be null: then the endpoints answer 503).
- `VisibleIndex(req, name)`: the index lookup shared by `/api/tree` and `/api/tree/path` (own index first, then
  shared; never another visitor's, never the load test's).
