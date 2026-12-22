# INC001 — Intermittent Ubuntu boot stalls

**2026-12-22 · Boot stalls mitigated · Root cause unresolved**

Ubuntu Server 24.04.5 (kernel `6.8.0-155-generic`) intermittently stalled at `Loading essential drivers` under VirtualBox 7.2.20 on Windows 11. SSH remained unavailable during the stall. Some boots resumed after a keypress. One required pausing and resuming the VM.

## Confirmed findings

- During one stall, Linux reported a 251.95-second delay in an RCU timer wakeup. VirtualBox recorded 251.71 seconds of timer lag.
- On another boot, the watchdog reported a 32-second CPU 1 soft lockup. The stack trace placed `modprobe` inside the RAID6 benchmark in `raid6_pq`.
- Both `raid456` and `btrfs` depend on `raid6_pq`. The VM used ext4 on linear LVM for root, ext4 for boot and no active software RAID arrays.

## Mitigation and verification

After a one-boot GRUB test, the following line was added to `/etc/default/grub.d/99-p2p-lab.cfg` followed by `sudo update-grub`. Recovery mode retained its original parameters.

```sh
GRUB_CMDLINE_LINUX_DEFAULT="${GRUB_CMDLINE_LINUX_DEFAULT} modprobe.blacklist=raid456,btrfs"
```

| Individual boot | Kernel | Userspace | Total |
| --- | ---: | ---: | ---: |
| Earlier affected boot | 267.731 s | 5.985 s | 273.716 s |
| Default boot immediately before test | 40.192 s | 6.109 s | 46.302 s |
| One-time override | 7.005 s | 6.284 s | 13.290 s |
| Persistent configuration | 6.612 s | 5.742 s | 12.354 s |

Both test boots reached login without intervention. Neither startup journal showed RAID6 benchmarks, soft lockups or RCU stalls. Local SSH worked and Tailscale reported the node online.

## Remaining uncertainty

Delayed virtual timer interrupts or vCPU scheduling could explain the observations. The evidence does not isolate a faulty component. A 62-second soft lockup recurred 15 minutes after the persistent boot. Long-term boot reliability remains unverified.

## Rollback

Remove `/etc/default/grub.d/99-p2p-lab.cfg`, run `sudo update-grub` and verify the normal boot entries before restarting. Reassess the workaround before adopting Btrfs or software RAID 4/5/6.
