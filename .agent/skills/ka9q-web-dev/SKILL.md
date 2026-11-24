---
name: ka9q-web-dev
description: Build, deploy, and test C backend and JS/HTML frontend changes for ka9q-webant against ka9q-radio and RX-888 hardware on mintbee.
---

# ka9q-webant Development Workflow

## Strict Workspace Boundaries
- **Active Repository Only:** Perform all file reads, edits, builds, and git operations exclusively inside `/home/wsprdaemon/ka9q-webant` (remote `https://github.com/wa2n-code/ka9q-webant.git`).
- **Untouched Legacy Directories:** NEVER read, edit, build, clean, or run git commands inside `/home/wsprdaemon/ka9q-web` or `/home/wsprdaemon/ka9q-web1`.

## Architecture & Source Layout
- **C Backend:** `ka9q-web.c`, `misc.c`, `multicast.c`, `rtp.c`, `status.c`, `decode_status.c` linked with `-lonion -lbsd -lm -ldl`.
- **Web Frontend:** Static HTML/JS/CSS assets located in `html/`.

## Build, Install & Hardware Test Loop
1. **Compile:** Run `make` inside `/home/wsprdaemon/ka9q-webant` to build the `ka9q-web` binary. Ensure zero compiler errors or new warnings.
2. **System Install (Ask First):** Installing deploys `ka9q-web` to `/usr/local/sbin` (`-m 755`) and `html/*` to `/usr/local/share/ka9q-web/html/` (`-m 644`) via `sudo make install`. Always ask for explicit confirmation before running `sudo make install` because it overwrites the active system-wide binary and web assets.
3. **Service & Debug Run (Ask First):** The hardware test script `/home/wsprdaemon/s2.sh` restarts `radiod@rx888-web` via `systemctl` and launches `KA9Q_DEBUGTAG=1 ka9q-web -m web.local`. Always ask before restarting `radiod@rx888-web` or running `./s2.sh` so active SDR/WSPR reception is not unexpectedly interrupted.
4. **Rollback Note:** If a test build in `/usr/local/` needs to be reverted to the original production state, inform the user that running `sudo make install` from `/home/wsprdaemon/ka9q-web` restores the untouched baseline.
