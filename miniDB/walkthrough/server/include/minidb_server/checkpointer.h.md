# Walkthrough: `server/include/minidb_server/checkpointer.h` (M9)

**Library analogy.** A clerk who, whenever the register has grown by another few pages since they last looked,
makes everyone pause, puts every book back on the shelf, and (if nobody is mid-task) starts a fresh register.

The engine checkpoints only when it opens and closes. A server runs for weeks, so without a periodic checkpoint
the log would only shrink at restarts. The checkpointer wakes every 2 s and checkpoints if 8 MB of log has been
written since its last checkpoint. 8 MB because a checkpoint pauses writers while it flushes the dirty pages (at most
the 4 MB pool): often enough to keep the log small, rarely enough not to stutter.
