# Walkthrough: `bench/bench_recovery.cpp` (M2)

**Question:** how long does recovery take as the log after the last checkpoint grows, and how much log
does one insert produce?

```
./build/bench_recovery [sizes_mb=1,4,16,64] [reps=3] [loser_ops=1000]
```

## Method
1. **Log volume:** in-process, 20,000 random inserts in transactions of 50, real node sizes; print log bytes
   and records per insert.
2. For each size: a child opens a fresh database (one checkpoint), commits transactions of 50 random
   inserts until the log holds the target size after that checkpoint, runs a loser of `loser_ops` inserts,
   forces the log, and SIGKILLs itself. A 65,536-frame pool means no data page is ever written: **worst
   case, everything must be redone.** (fsync is off only while generating; SIGKILL does not lose data
   already written to the OS.)
3. The parent recovers `reps` fresh, fsynced copies and reports the median per phase, with the OS cache
   warm and with it dropped (`fsync` + `posix_fadvise(DONTNEED)`).

## Result (`bench/results/recovery_2026-12-08.md`, shared VM)
- **7,170 bytes and 2.05 records per random insert.**
- Recovery: 67.8 ms for 8.0 MB of log, 83.9 ms for 11.0 MB, 139.6 ms for 23.1 MB, 388.0 ms for 71.0 MB
  (warm). Analysis and redo each cost about 2.5 ms per MB; undoing 1,000 inserts about 23 ms regardless
  of log size.
- The log sizes are bigger than the 1/4/16/64 MB targets because the 1,000-insert loser adds about 7 MB.
- Dropping the OS cache made no measurable difference. It did work (checked with `mincore`: residency 1.0
  -> 0.0), so the virtual disk is fast enough here that recovery is CPU-bound (per-record `pread`, CRC,
  copies). Not representative of a slow disk.
