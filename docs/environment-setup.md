# Lab environment and access

The Windows host runs VirtualBox and holds the primary Git checkout. The Ubuntu guest `p2p-lab-01` runs Docker Engine and provides persistent storage for qBittorrent.

## Management access

| Access path | Configuration |
| --- | --- |
| Local SSH | Windows PowerShell · `ssh p2p-lab-01` · Ed25519 key authentication |
| VirtualBox NAT | Windows `127.0.0.1:2222` forwards to guest TCP port `22` |
| Guest firewall | UFW allows SSH on `enp0s3` from the VirtualBox gateway `10.0.2.2` |
| Remote access | Tailscale provides private connectivity to the guest |
| Console | VirtualBox Manager on Windows provides direct access during boot or an SSH outage |

Hardware and network settings are in the [VM baseline](vm-baseline.md).

## Repository workflow

Changes originate in the Windows checkout on `main` and reach the guest through GitHub. The guest checkout at `~/p2p-infrastructure-lab` updates manually with `git pull --ff-only`. A push to GitHub leaves the running VM unchanged.

## Container runtime

Docker Engine 29.10.2 and Compose v5.8.1 are installed from Docker’s stable APT repository for Ubuntu 24.04. The Docker service starts automatically at boot. Administrators use `sudo docker` from the guest shell.

[Configuration and downloads](qbittorrent-storage.md) reside under `/srv/qbittorrent`, outside the Git checkout.
