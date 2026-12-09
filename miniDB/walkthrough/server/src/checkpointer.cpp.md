# Walkthrough: `server/src/checkpointer.cpp` (M9)
- The thread loop is the same pattern as the visitor sweeper: `wait_for` with a stop predicate, the mutex released
  while working, the stop flag set under the mutex in the destructor (no lost wake-up).
- "Log written since the last checkpoint" uses `BytesAppended()` (bytes ever appended by this process), not LSNs or
  the file size: it says exactly what is meant and is unaffected by truncation.
- An exception from `Checkpoint` is printed, not thrown: an exception escaping a thread would terminate the server.
- Test: `CheckpointerTest.CheckpointsTruncateTheLogWhileTheServerRuns` (64 KB threshold, 50 ms interval): after 400
  logged inserts (over 1 MB written) there were checkpoints and truncations, and the log file's peak size stayed
  under 1 MB.
