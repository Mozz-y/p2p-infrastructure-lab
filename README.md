# P2P Infrastructure Lab

An infrastructure and operations learning project using qBittorrent as the application workload on a dedicated local Ubuntu Server VM.

The project focuses on reproducible deployment, private management access, monitoring, automation, troubleshooting and recovery.

## Planned scope

- Ubuntu Server administration and SSH access

- Docker Compose deployment with persistent storage

- Nginx reverse proxy and private HTTPS access

- Prometheus and Grafana monitoring

- Tested backups and restoration

- Health-check automation and repository validation

- Documented failure investigations and operational runbooks

## Documentation

- [VM baseline](docs/vm-baseline.md) — Virtual machine configuration, networking, firewall and SSH settings.
- [Lab environment and access](docs/environment-setup.md) — Host and guest roles, management access, repository workflow and Docker runtime.
- [qBittorrent storage](docs/qbittorrent-storage.md) — Filesystem layout, permissions and mount behaviour.
- [qBittorrent deployment](docs/qbittorrent-deployment.md) — Container configuration, service lifecycle, peer ports and Web UI access.
- [qBittorrent operations](docs/qbittorrent-operations.md) — Service controls, health checks, logs, configuration validation and container recreation.
- [systemd services](systemd/) — Service definitions, startup dependencies, restart policies and graceful shutdown behaviour.
- [Incident reports](docs/incidents/) — Documented incidents, investigations, mitigations and recovery procedures.

## Attribution

qBittorrent is developed and maintained by its upstream contributors. This project focuses on the infrastructure configuration, operational automation and documentation surrounding the application.

Third-party components retain their respective licenses.
