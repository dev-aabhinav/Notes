# `bench/k6/lib.js`

## What this file is for (plain English first)
Every cardboard customer in a rehearsal screening wears a **badge that says
"REHEARSAL"**, three times over: on their coat (User-Agent), on a ticket
stub the front desk files (the `X-Load-Test` header, which the API copies
into its log and trace), and with a **home address from a street that only
exists for rehearsals** (198.18.0.0/15, reserved by RFC 2544 for
benchmarks). This file hands out the badges, plus a few shared helpers.

## Concepts introduced here
- **k6 modules**: scripts `import` from each other like ES modules.
- **`__ENV`**: k6's view of `-e NAME=value` flags and environment variables.
- **RFC 2544 / 198.18.0.0/15**: an address range set aside for network
  benchmarks; it will never be a real visitor's address.
- **`X-Forwarded-For`**: the header a proxy adds with the client's address;
  the load-test API trusts one hop, so each fake address is its own client.

## Block by block
- Header comment: the labelling contract.
- `API`, `MEDIA`, `RUN`: where to send requests and the run id.
- `fakeIP(n)`: maps n onto the 131,072 addresses of 198.18.0.0/15
  (198.18.x.y, then 198.19.x.y).
- `apiHeaders(n, extra)`: User-Agent, `X-Load-Test`, `X-Forwarded-For`,
  JSON content type, plus any extras.
- `mediaHeaders()`: the labels only (storage and the CDN need no JSON or
  forwarded address).
- `uniq(vu, iter)`: a unique id per virtual user and iteration.
- `playlistURIs(body, baseURL)`: the non-comment lines of an HLS playlist,
  turned into full URLs relative to the playlist.

## Tests
Used by every M9 run; the API log check (every M9-binary request line had
`load_test`) proves the labels arrive.

## What would break if removed
All three k6 scripts. Without the labels, load-test traffic in logs would
be indistinguishable from people.
