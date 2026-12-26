# qBittorrent storage

On `p2p-lab-01`, configuration and session state use the 19 GiB root filesystem. Downloads have a dedicated 15 GiB ext4 volume. Both logical volumes belong to `ubuntu-vg`.

## Paths and permissions

The application account is `qbittorrent` (UID 110, GID 110). Its login shell is `/usr/sbin/nologin`.

| Guest path | Purpose | Owner and group | Mode |
| --- | --- | --- | --- |
| `/srv/qbittorrent` | Service directory | `root:root` | `0755` |
| `/srv/qbittorrent/config` | Settings and session state | `qbittorrent:qbittorrent` | `0750` |
| `/srv/qbittorrent/downloads` | Volume mount point | `root:root` | `0755` |
| `/srv/qbittorrent/downloads/data` | Downloaded files | `qbittorrent:qbittorrent` | `0750` |

## Mount behaviour

The `/etc/fstab` entry identifies `/dev/ubuntu-vg/qbittorrent-data` by filesystem UUID and uses `defaults,nofail`. Ubuntu can finish booting even if the volume is unavailable.

**The mount point and the download directory are distinct.** The `downloads` directory remains visible without the volume. Its `data` subdirectory exists only on the mounted filesystem. Recreating `data` while the volume is absent would put downloads on the root filesystem.

## Verified behaviour

The service account could create and delete files in `config` and `downloads/data`. Both parent directories rejected writes. After a VM reboot, the volume mounted automatically and all four directories retained their ownership and permissions.