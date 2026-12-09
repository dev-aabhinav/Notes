# Walkthrough: `deploy/setup-vm.sh` (M10)

One-time VM setup, piped from GitHub into `sudo bash`. Every step can be repeated safely (idempotent):
1. **Packages:** Docker and the compose plugin from Ubuntu, `unattended-upgrades` (automatic security updates),
   `iptables-persistent` (keeps firewall rules across reboots).
2. **Firewall:** Oracle's Ubuntu images end the `INPUT` chain with a REJECT rule; ACCEPT rules for 80 and 443 are
   inserted at the top, only if not already there (`iptables -C` checks), then saved.
3. **Files** into `/opt/minidb`, and an `.env` from the example if none exists (never overwritten).
4. The login user joins the `docker` group (the deploy workflow's SSH user runs `docker compose`).

`set -euo pipefail`: stop at the first error, unset variables are errors, a failing command inside a pipe fails it.
**Not tested on a real Oracle VM** (no account here); its pieces were tested in containers where possible.
