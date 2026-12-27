# qBittorrent operations

Commands run on the Ubuntu guest `p2p-lab-01` from any directory. The [deployment reference](qbittorrent-deployment.md) lists the installed files and the Windows SSH tunnel for Web UI access.

## Service management

systemd supervises foreground Compose. Starting Compose separately bypasses the unit's mount check and restart policy.

| Operation | Command | Expected result |
| --- | --- | --- |
| Start | `sudo systemctl start qbittorrent.service` | Service starts and the Web UI becomes available |
| Stop | `sudo systemctl stop qbittorrent.service` | Service becomes inactive and the container exits with code 0 |
| Restart | `sudo systemctl restart qbittorrent.service` | Clean deactivation followed by startup |

## Health checks

```sh
systemctl show qbittorrent.service -p ActiveState -p SubState -p Result -p NRestarts
sudo docker compose -f /etc/p2p-infrastructure-lab/compose.yaml ps -a
curl -sS --retry 10 --retry-connrefused --retry-delay 1 -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:8080/
```

Normal operation shows `active`, `running`, `Result=success`, a running container and HTTP 200. A rising `NRestarts` indicates repeated automatic restarts. After an intentional stop, omit the HTTP check and expect `inactive`, `dead` and `Exited (0)`.

## Logs

```sh
sudo journalctl -u qbittorrent.service _PID=1 -b -n 30 --no-pager
sudo docker compose -f /etc/p2p-infrastructure-lab/compose.yaml logs --tail 50 --no-color qbittorrent
```

The journal shows systemd lifecycle events for the current boot. Check for successful deactivation before the latest start. Container logs can include temporary credentials. Keep raw output private.

## Configuration validation

```sh
sudo docker compose -f /etc/p2p-infrastructure-lab/compose.yaml config --quiet &&
sudo systemd-analyze verify /etc/systemd/system/qbittorrent.service &&
echo "Configuration valid"
```

Resolve validation errors before restarting or replacing the container.

## Container recreation

Recreation interrupts transfers and discards the container's writable layer. The [persistent directories](qbittorrent-storage.md) must remain intact. Record the current torrent, progress and save path in the Web UI before stopping.

**1. Check the installed configuration above, then inspect the mount and container.**

```sh
findmnt -rn -M /srv/qbittorrent/downloads -S /dev/ubuntu-vg/qbittorrent-data -t ext4 -O rw
sudo docker inspect p2p-infrastructure-lab-qbittorrent-1 \
  --format '{{.Id}} {{.Image}}{{range .Mounts}}{{println}}{{.Source}} -> {{.Destination}} RW={{.RW}}{{end}}'
```

Record both IDs. Stop the procedure if the mount check returns no output or either read-write mapping differs from `/srv/qbittorrent/config` → `/config` and `/srv/qbittorrent/downloads/data` → `/downloads`.

**2. Stop the service and confirm a clean exit.**

```sh
sudo systemctl stop qbittorrent.service
systemctl show qbittorrent.service -p ActiveState -p Result -p ExecMainStatus
sudo docker compose -f /etc/p2p-infrastructure-lab/compose.yaml ps -a
```

Proceed only with `inactive`, `Result=success`, `ExecMainStatus=0` and container status `Exited (0)`.

**3. Remove the stopped container and start the replacement.**

```sh
sudo docker compose -f /etc/p2p-infrastructure-lab/compose.yaml rm qbittorrent
```

Confirm only if the prompt lists just `p2p-infrastructure-lab-qbittorrent-1`. After removal succeeds, start the unit.

```sh
sudo systemctl start qbittorrent.service
```

## Post-operation verification

Repeat the [health checks](#health-checks) and review the [journal](#logs). After recreation, repeat the mount and container inspection. With an unchanged deployment, the container ID changes, the image ID stays the same and both mappings remain read-write.

Sign in through the SSH tunnel with the existing credentials. Confirm the saved torrent, progress and path. For a completed download, compare the file checksum with its original verified value. If state is missing, inspect the mounts and logs before adding torrents or writing new data.