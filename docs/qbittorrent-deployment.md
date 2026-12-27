# qBittorrent deployment

`p2p-lab-01` runs one qBittorrent 5.3.2 instance. Docker Compose pins the LinuxServer.io image (`lscr.io/linuxserver/qbittorrent`) by SHA-256 digest so deployments use the same build until the digest changes.

## Service configuration

The service reads the installed files on the Ubuntu guest. Updating the Git checkout alone leaves the running deployment unchanged.

| Repository file | Installed path |
| --- | --- |
| [compose.yaml](../compose.yaml) | `/etc/p2p-infrastructure-lab/compose.yaml` |
| [qbittorrent.service](../systemd/qbittorrent.service) | `/etc/systemd/system/qbittorrent.service` |

| Compose variable | Value | Purpose |
| --- | --- | --- |
| `PUID` | `110` | Guest service account UID |
| `PGID` | `110` | Guest service group GID |
| `TZ` | `Etc/UTC` | Container time zone |
| `UMASK` | `027` | Removes group write and all other-user permissions from new files and directories |
| `WEBUI_PORT` | `8080` | Web UI and API port |
| `TORRENTING_PORT` | `6881` | Peer listening port |

## Persistent storage

| Container path | Guest bind mount | Contents |
| --- | --- | --- |
| `/config` | `/srv/qbittorrent/config` | Application settings, authentication data and session state |
| `/downloads` | `/srv/qbittorrent/downloads/data` | Default save path on the dedicated 15 GiB volume |

Both mounts are read-write. Compose has `create_host_path: false` on both sources. Before startup, systemd checks that the [downloads volume](qbittorrent-storage.md) is mounted read-write as ext4 at `/srv/qbittorrent/downloads`. A failed check blocks application startup.

## Network and management access

| Guest binding | Container port | Purpose |
| --- | --- | --- |
| `127.0.0.1:8080/tcp` | `8080/tcp` | Web UI and API over an SSH tunnel |
| All guest interfaces | `6881/tcp` | TCP peer connections on guest port 6881 |
| All guest interfaces | `6881/udp` | µTP peer connections on guest port 6881 |

VirtualBox NAT has no inbound forwarding rule for peer traffic. UPnP and NAT-PMP are disabled in qBittorrent.

The Windows host reaches the Web UI at `http://127.0.0.1:8080/` while the following [SSH connection](environment-setup.md) is open in PowerShell.

```powershell
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8080:127.0.0.1:8080 p2p-lab-01
```

Web UI credentials are managed in qBittorrent and stored outside Git. Authentication bypasses for localhost and trusted subnets are disabled. Host header validation, CSRF protection and clickjacking protection are enabled.

## Service lifecycle

systemd supervises foreground Compose through `qbittorrent.service`. Docker's restart policy is `no`. The unit starts after Docker and the downloads mount, retries failures after 10 seconds and limits starts to five per 120 seconds.

On shutdown, Compose allows the container 30 seconds to stop. The unit then waits for foreground Compose to exit. Each stop command has a 60-second timeout.

## Verified behaviour

| Check | Observed result |
| --- | --- |
| Configuration | The installed Compose file and systemd unit matched the repository and passed validation. |
| Storage | Both bind mounts passed write-access checks inside the container as UID/GID `110:110`. The downloaded ISO had mode `0640` and owner `qbittorrent:qbittorrent`. |
| Transfer | The official Ubuntu Server 24.04.5 LTS AMD64 torrent reached 100%. The 3.80 GiB ISO matched [Canonical's SHA-256 checksum](https://releases.ubuntu.com/24.04/SHA256SUMS). |
| Service restart | The journal recorded a clean stop and start. The Web UI accepted the saved credentials and retained the download path, peer settings and authentication controls. |
| Container recreation | The replacement had a new container ID and the same image ID. The torrent resumed seeding at 100% and the ISO checksum still matched. |
| VM reboot | The downloads volume mounted read-write. The same container started automatically, the Web UI showed the completed torrent seeding and the ISO checksum still matched. |

Routine checks and container replacement are covered in [qBittorrent operations](qbittorrent-operations.md).