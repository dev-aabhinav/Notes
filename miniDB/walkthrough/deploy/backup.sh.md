# Walkthrough: `deploy/backup.sh` (M10)
- **Why stop the server:** a running database's data file and log can be copied at different moments (an
  inconsistent pair). `docker compose stop` sends SIGTERM; the server's closing checkpoint flushes every page and
  truncates the log (M9), so the files on the volume are one consistent state. A few seconds of downtime.
- `trap ... EXIT`: the server is started again even if `tar` fails.
- `tar` runs inside the miniDB image (the only way to reach a named volume) as the host user (`--user`), so the archive
  belongs to that user; the data files are readable by everyone.
- Keeps the newest 7 archives. Tested: the archive contains `minidb.db/.wal/.master`; a restore from it worked.
