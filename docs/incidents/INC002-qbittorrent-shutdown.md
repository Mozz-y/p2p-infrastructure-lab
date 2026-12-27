# INC002 — qBittorrent shutdown reported as failed

**2026-12-27 · Shutdown mitigation verified**

During a manual restart, systemd recorded a failed stop for `qbittorrent.service`. The service started again and the Web UI returned HTTP 200. A separate stop reproduced the failure and left the unit in the `failed` state.

## Confirmed findings

The unit supervises the foreground `docker compose up` process. With Docker Compose v5.8.1, systemd recorded exit status 130 for that process even though the qBittorrent container exited with code 0 and `OOMKilled=false`.

| Stop method | Compose exit | Container exit |
| --- | ---: | ---: |
| Original unit with explicit Compose stop | 130 | 0 |
| Direct Compose stop outside systemd | 0 | 0 |
| Explicit stop followed by a two-second delay | 0 | 0 |
| Signal-only shutdown without an explicit stop | 130 | 0 |
| Explicit stop followed by a wait for foreground Compose | 0 | 0 |

The results suggest that systemd signalled the foreground process during cleanup. The exact signal sequence was not traced.

## Mitigation and verification

The [service unit](../../systemd/qbittorrent.service) retains the 30-second container stop timeout. A second `ExecStop` checks every 100 ms whether the foreground process still exists. The existing `TimeoutStopSec=60s` bounds the wait.

The journal recorded successful deactivation during both stop and restart tests. The Web UI returned HTTP 200 after restart.

After unit or Compose changes, check the stop result in the journal as well as Web UI availability. A successful start can obscure a failed stop.

## Rollback

Remove the second `ExecStop` directive from the service unit and run `sudo systemctl daemon-reload`. Confirm that only the original Compose stop command remains with `systemctl show qbittorrent.service -p ExecStop`. Exit status 130 may recur on shutdown.
