# `bench/charts/api_read_p95.py`

## What this file is for (plain English first)
Draws the **one picture** of M9: p95 latency against requests per second,
before and after the fix. It reads the numbers from the committed raw k6
output, so the chart can always be redrawn and never contains a number
typed by hand (the honesty rule applies to pictures too).

## Concepts introduced here
- **Log scale**: the values run from 1.6 ms to 7.5 s; on a linear axis
  everything below 100 ms would be a flat line on zero.
- **Direct labels instead of only a legend**, plus different marker shapes
  (circle, square): the series can be told apart without colour.
- **Light and dark** colours inside the SVG with `prefers-color-scheme`.
- **Reference line**: the 200 ms target, dashed and grey (recessive).
- **Caveat on the chart**: "load-test traffic, one machine" and where
  requests were dropped are in the subtitle, so they travel with the image.

## Block by block
- `to_ms`: k6 prints µs, ms, s, m; everything becomes ms.
- `series(raw, label)`: splits the raw log at `######## name ########`
  headers, keeps `api-read-<label>-r<rate>.log`, reads the overall p95.
- Layout constants and `x()`/`y()` (y is log10).
- SVG: title and description (accessibility), styles, background, title
  and caveat lines, grid and axis labels, target line, the two lines with
  markers, end labels; written to `docs/img/m9-api-read-p95.svg`.

## Tests
None; it was rendered and looked at. Standard library only.

## What would break if removed
The chart in BENCHMARKS.md could not be redrawn from data.
