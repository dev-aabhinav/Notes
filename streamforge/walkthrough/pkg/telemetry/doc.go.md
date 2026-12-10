# `pkg/telemetry/doc.go`

## What this file is for (plain English first)
The package's cover page. `pkg/telemetry` is the **studio's paperwork
office**: it prints the job sheets with a reference number (traces), copies
that number onto every note people write (logs), and runs the little room
where the manager's gauges can be read (the `/metrics` server). Both the API
and the worker use it, which is why it lives in `pkg/`.

## Concepts introduced here
- **Package documentation** (`doc.go`): a file holding only the package
  comment, which `go doc` and pkg.go.dev show as the package's description.

## Block by block
- The comment names the two ADRs (0014, 0028), what the package holds
  (tracing setup, trace context through the queue, trace ids in logs, the
  registry and `/metrics` server), the job-sheet picture, and the promise
  that all of it is optional: no endpoint means no export, and nothing in
  the request path waits on Prometheus or the trace backend.

## What would break if removed
Nothing at run time; `go doc` would show no description.
