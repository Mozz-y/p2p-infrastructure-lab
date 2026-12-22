# Environment setup and access

**Runs on:** Windows host (PowerShell) and Ubuntu guest (Bash).

## Prerequisites

- VirtualBox VM configured according to the [VM baseline](vm-baseline.md).
- Git installed on both systems.
- Windows OpenSSH client with an authorized private key.

## Steps

### 1. Start the VM

**Windows host — VirtualBox Manager**

1. Select `p2p-lab-01`.
2. Click **Start**.
3. Wait for Ubuntu to reach the login prompt.

### 2. Connect through SSH

**Windows host — PowerShell**

```powershell
ssh -i "$HOME\.ssh\<private-key>" -p 2222 <username>@127.0.0.1
```

With the local SSH alias configured:

```powershell
ssh p2p-lab-01
```

### 3. Clone the repository

**Ubuntu guest — Bash**

Run once during initial setup.

```bash
git clone https://github.com/Mozz-y/p2p-infrastructure-lab.git ~/p2p-infrastructure-lab
```

### 4. Synchronize configuration

Commit and push changes from the Windows host before updating the guest.

**Ubuntu guest — Bash**

```bash
cd ~/p2p-infrastructure-lab
git pull --ff-only
```

## Verification

Run the following commands in both repository copies:

```bash
git rev-parse HEAD
git status
```