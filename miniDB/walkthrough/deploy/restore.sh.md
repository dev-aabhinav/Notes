# Walkthrough: `deploy/restore.sh` (M10)
Stops the server, saves the current state as `before-restore-<time>.tgz` (in case the chosen backup is the wrong
one), empties the volume, unpacks the archive, gives the files back to the server's user (`chown`, as root inside a
throwaway container), starts the server. Tested: after a restore the server opened the restored files (no "created
the shared demo tables" in its log) and answered queries.
