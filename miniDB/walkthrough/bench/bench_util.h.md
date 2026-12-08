# Walkthrough: `bench/bench_util.h`

Helpers shared by the benchmarks (namespace `bench`).

| Function | What | Why this way |
|---|---|---|
| `Clock = std::chrono::steady_clock` | the timer | `steady_clock` never jumps backwards (unlike `system_clock`, which NTP can adjust); right for measuring durations |
| `Median(v)` | middle value after sorting | robust to one slow run (a context switch on a shared VM); the mean would be dragged up |
| `Spread(v)` | `(max - min) / median` | a quick noise indicator printed as `±x%`; large spread = do not trust small differences |
| `Verbose()` | `BENCH_VERBOSE` env var set? | `static const bool` inside the function is computed once, on first call |
| `PrintRuns(label, param, v)` | every individual run to stderr | raw data for the results files (the honesty rule: keep raw output) |
| `TimeOnce(fn, &checksum)` | times one call of `fn`, stores its checksum | the checksum is *used*, so the optimiser cannot delete the work being timed (dead-code elimination would otherwise make loops take 0 ns) |
| `ResidentFraction(path)` | fraction of the file currently in the OS page cache | `mmap` the file, ask the kernel with `mincore` which pages are resident; proves a "cold" run really started cold |

**C++ feature: `template <typename Fn> double TimeOnce(Fn&& fn, ...)`**: accepts any callable (lambda,
function). `Fn&&` in a template is a *forwarding reference*: it binds to temporaries and to named
lambdas without copying.

`auto [lo, hi] = std::minmax_element(...)`: structured bindings again (C++17), unpacking a pair of
iterators.

Note: `ResidentFraction` does not check errors from `open`/`mmap`; acceptable for a benchmark helper
whose input file was just created by the same program.
