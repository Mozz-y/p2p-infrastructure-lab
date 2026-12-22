# Dedicated Ubuntu VM baseline



## Configuration



```text

Hypervisor:          Oracle VirtualBox 7.2.20
VM name / hostname:  p2p-lab-01
Operating system:    Ubuntu Server 24.04.5 LTS (Noble Numbat)
CPU:                 2 vCPUs
Memory:              4096 MB
Disk:                40 GB, VDI, dynamically allocated
Firmware:            BIOS
Graphics:            VMSVGA
Root filesystem:     ext4 on LVM, 19 GiB
Network adapter 1:   NAT
Network cable:       Connected
Other adapters:      Disabled
Guest interface:     enp0s3
IPv4 assignment:     DHCP
Guest IPv4 address:  10.0.2.15/24
Default gateway:     10.0.2.2
Port forwarding:     TCP 127.0.0.1:2222 -> guest:22 (SSH)
Management access:   Windows localhost only
Firewall:            UFW
Firewall status:     Active, enabled on startup
Default incoming:    Deny
Default outgoing:    Allow
Default routed:      Disabled
Firewall logging:    Low
SSH inbound rule:    Allow TCP from 10.0.2.2 to port 22 on enp0s3
SSH server:          OpenSSH
SSH activation:      systemd socket activation
SSH auth:            Ed25519 public key, password

```

