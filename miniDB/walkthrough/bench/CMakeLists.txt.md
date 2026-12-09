# Walkthrough: `bench/CMakeLists.txt`

```cmake
foreach(prog bench_range_scan bench_lookup cache_probe hash_growth bench_flooding)
    add_executable(${prog} ${prog}.cpp)
    target_link_libraries(${prog} PRIVATE minidb_engine)
endforeach()
add_executable(map_node_gaps map_node_gaps.cpp)
```

- A `foreach` loop instead of five copy-pasted pairs of lines: each benchmark is one `.cpp` file with
  the same name as the program, linked to the engine.
- `map_node_gaps` only measures `std::map` memory layout, so it does not link the engine.
- `PRIVATE`: the benchmark uses the engine, but nothing links *against* a benchmark, so nothing
  needs to inherit the dependency.

**Rule from the comment:** benchmark numbers only count from the Release build. A Debug or sanitizer
build can be 2-20x slower, and those numbers would be wrong to report. Every reported number goes in
`bench/results/` with date, command and machine specs.

What each benchmark measures is covered in the M1 walkthroughs of the benchmark sources and in
`bench/README.md`.

## M2 change
`bench_recovery` added to the `foreach` list.

## M3 change
`bench_concurrency` and `bench_pool_contention` added; all benchmarks link `Threads::Threads`.
`bench_table` added to the `foreach` list (M5).

`bench_sql` added (M6).
