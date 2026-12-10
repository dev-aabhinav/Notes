# `api/config_test.go`

`env(map)` turns a map into a `getenv` function: **Go concept: closures** (the
returned function remembers `m`). Three tests: defaults, every error reported
at once (`strings.Contains` on the joined message for each variable name), and
overrides. No real environment variables are touched.
