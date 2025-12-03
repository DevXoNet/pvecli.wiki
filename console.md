# console

Flexible console access to VMs and LXC containers with multiple access modes.

## Overview

The `console` command provides flexible console access to VMs and containers through four different modes:

1. **Browser mode** (default): Opens noVNC web console via SSH tunnel
2. **Terminal mode**: Direct terminal access via SSH (qm terminal for VMs, pct enter for LXC)
3. **VNC Viewer mode**: Opens native VNC client application
4. **SSH mode**: Direct SSH connection to VM/container with IP auto-detection

The command automatically detects which node hosts the instance and establishes the appropriate connection.

## Usage

```bash
pvecli console <vmid> [flags]
```

### Flags

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--ssh` | | bool | false | Open SSH console to host node |
| `--terminal` | `-t` | bool | false | Open terminal directly (no VNC) |
| `--vncviewer` | `-v` | bool | false | Open VNC viewer client |
| `--browser` | `-b` | bool | true | Open browser automatically (browser mode) |
| `--user` | `-u` | string | root | SSH user (default: from config or 'root') |
| `--key` | `-k` | string | ~/.ssh/id_rsa | SSH key path (default: from config) |
| `--port` | `-p` | int | 22 | SSH port (default: from config or 22) |
| `--local-port` | `-l` | int | 5900 | Local port for SSH tunnel |
| `--remote-port` | `-r` | int | auto | Remote VNC port (auto-detected) |

## Modes

### 1. Browser Mode (Default)

Opens noVNC web console in your browser via SSH tunnel.

```bash
# Open browser console (default)
pvecli console 240

# Tunnel only, no browser
pvecli console 240 --browser=false

# Custom local port
pvecli console 240 --local-port 12345
```

**How it works:**
1. Detects node hosting the VM/container
2. Creates SSH tunnel: `localhost:5900 -> node:5900`
3. Opens Proxmox noVNC URL in browser
4. Press Ctrl+C to close tunnel

**Exit:** Press `Ctrl+C` to close the tunnel

### 2. Terminal Mode

Direct terminal access via SSH (no VNC needed).

```bash
# Open terminal console
pvecli console 240 --terminal
pvecli console 240 -t
```

**How it works:**
- **For VMs**: Runs `qm terminal <vmid>` via SSH
- **For LXC**: Runs `pct enter <vmid>` via SSH

**Exit Instructions:**
- **VM**: Press `Ctrl+O` to exit serial terminal, then type `exit` for SSH
- **LXC**: Type `exit` or press `Ctrl+D`, then type `exit` for SSH

### 3. VNC Viewer Mode

Opens native VNC client application.

```bash
# Open VNC viewer
pvecli console 240 --vncviewer
pvecli console 240 -v
```

**Supported VNC clients:**
- vncviewer (TightVNC)
- vinagre (GNOME)
- krdc (KDE)
- remmina

**Exit:** Press `Ctrl+C` to close the tunnel

### 4. SSH Mode

Direct SSH connection to VM/container with automatic IP detection.

```bash
# SSH to VM/container (auto-detects IP)
pvecli console 502 --ssh

# SSH with custom user
pvecli console 502 --ssh --user admin

# SSH with custom key and port
pvecli console 502 --ssh --key ~/.ssh/custom_key --port 2222
```

**How it works:**
1. Locates VM/container on cluster
2. Gets IP from QEMU Guest Agent (VMs) or network config (containers)
3. Connects directly via SSH
4. Falls back to node SSH if IP detection fails

**Exit:** Type `exit` or press `Ctrl+D`

## Examples

### Basic Usage

```bash
# Browser mode (default) - noVNC
pvecli console 240

# Terminal mode for quick access
pvecli console 240 -t

# VNC viewer mode
pvecli console 240 -v

# SSH mode with IP detection
pvecli console 502 --ssh
```

### Browser Mode Example

```bash
$ pvecli console 240
Locating instance 240...
Found VM 240 on node node01 (192.168.99.4)
VNC display: 0, VNC port: 5900
Creating SSH tunnel: localhost:5900 -> 192.168.99.4:5900
SSH tunnel established!

noVNC Console URL:
   https://192.168.99.4:8006/?console=kvm&novnc=1&vmid=240&node=node01

Opening browser...
Alternative: Use VNC client to connect to localhost:5900
   Example: vncviewer localhost:5900

Press Ctrl+C to close the tunnel...
```

### Terminal Mode Example (VM)

```bash
$ pvecli console 240 --terminal
Locating instance 240...
Found VM 240 on node node01 (192.168.99.4)
Opening terminal console via SSH...

╔══════════════════════════════════════════════════════════╗
║  HOW TO EXIT:                                            ║
║  Press Ctrl+O to exit serial terminal                    ║
║  Then type 'exit' to close SSH                           ║
╚══════════════════════════════════════════════════════════╝

starting serial terminal on interface serial0 (press Ctrl+O to exit)

Ubuntu 22.04.3 LTS vm-240 ttyS0

vm-240 login: root
Password:
root@vm-240:~#
```

### Terminal Mode Example (LXC)

```bash
$ pvecli console 109 --terminal
Locating instance 109...
Found Container 109 on node node01 (192.168.99.4)
Opening terminal console via SSH...

╔══════════════════════════════════════════════════════════╗
║  HOW TO EXIT:                                            ║
║  Type 'exit' or press Ctrl+D                             ║
║  Then type 'exit' to close SSH                           ║
╚══════════════════════════════════════════════════════════╝

root@docker:~#
```

### SSH Mode Example (VM with QEMU Guest Agent)

```bash
$ pvecli console 502 --ssh
Locating instance 502...
Getting IP from QEMU Guest Agent...
Found qemu 502 with IP 192.168.99.204
Connecting to root@192.168.99.204:22...

Linux dev 5.15.0-91-generic #101-Ubuntu SMP
root@dev:~#
```

### SSH Mode Example (LXC Container)

```bash
$ pvecli console 109 --ssh
Locating instance 109...
Getting IP from container config...
Found lxc 109 with IP 192.168.99.109
Connecting to root@192.168.99.109:22...

Linux docker 6.8.4-3-pve #1 SMP PREEMPT_DYNAMIC
root@docker:~#
```

### VNC Viewer Mode Example

```bash
$ pvecli console 240 --vncviewer
Locating instance 240...
Found VM 240 on node node01 (192.168.99.4)
VNC display: 0, VNC port: 5900
Creating SSH tunnel: localhost:5900 -> 192.168.99.4:5900
SSH tunnel established!

Opening VNC viewer...
   Using vncviewer
VNC viewer started

Press Ctrl+C to close the tunnel...
```

### SSH Mode - VM without Guest Agent (Fallback)

```bash
$ pvecli console 240 --ssh
Locating instance 240...
Getting IP from QEMU Guest Agent...
Could not get qemu IP: QEMU guest agent is not running

Falling back to node SSH connection...
After connecting, use:
  qm terminal 240    (for VM console)

Connecting to node node01 (192.168.99.4) as root@192.168.99.4:22...

Linux node01 6.14.11-4-pve #1 SMP PREEMPT_DYNAMIC
root@node01:~# qm terminal 240
```

## Configuration

### SSH Settings in Config

Add SSH settings to your environment in `~/.devxo/pve.yaml`:

```yaml
environments:
  homelab:
    api_url: https://192.168.99.4:8006/api2/json
    token_id: root@pam!pvecli
    token_secret: xxx
    insecure_skip_verify: true
    ssh_user: root
    ssh_key_path: /root/.ssh/id_rsa
    ssh_port: 22
default_env: homelab
```

Then simply run:
```bash
pvecli console <vmid>
```

### SSH Key Setup

Copy your SSH key to VMs/containers:

```bash
# For VMs/containers
ssh-copy-id root@192.168.99.204
ssh-copy-id root@192.168.99.35
```

Or use cloud-init for VMs:

```yaml
# cloud-init user-data
users:
  - name: root
    ssh_authorized_keys:
      - ssh-rsa AAAAB3NzaC1yc2E... root@proxmox
```

## Requirements

### For Browser Mode
- SSH access to Proxmox nodes
- SSH key authentication configured
- Web browser installed
- VNC enabled on VM (default for Proxmox VMs)

### For Terminal Mode
- SSH access to Proxmox nodes
- SSH key authentication configured
- **For VMs**: Serial console enabled (default in Proxmox)
- **For LXC**: Console access (may not work with unprivileged containers)

### For VNC Viewer Mode
- SSH access to Proxmox nodes
- SSH key authentication configured
- VNC client installed (vncviewer, vinagre, krdc, or remmina)
- VNC enabled on VM

### For SSH Mode
- **For VMs**: QEMU Guest Agent installed and running
- **For Containers**: Static IP configured in `net0`
- SSH server running in VM/container
- SSH key authentication configured
- **Fallback**: SSH access to Proxmox nodes

## VNC Port Calculation

Proxmox VMs use VNC for console access:

- **Default VNC port**: 5900 + display number
- **Display 0**: Port 5900 (most common)
- **Display 1**: Port 5901
- **Display 2**: Port 5902

The command auto-detects the display number from VM configuration.

## Troubleshooting

### SSH Connection Failed (All Modes)

```
Error: failed to start SSH tunnel: ...
```

**Solutions:**
1. Verify SSH key is configured: `ssh root@node01`
2. Check SSH settings in config: `~/.devxo/pve.yaml`
3. Ensure SSH service is running on nodes

### LXC Console Access Failed (Terminal Mode)

```
⚠️  LXC console access failed (common issue with unprivileged containers)
💡 Try using browser mode instead:
   pvecli console 109
```

**Solutions:**
1. Use browser mode: `pvecli console 109` (without --terminal)
2. SSH to node and run: `pct enter 109`
3. Use SSH mode: `pvecli console 109 --ssh`

### VNC Viewer Not Found (VNC Viewer Mode)

```
No VNC viewer found. Please install one of: [vncviewer vinagre krdc remmina]
```

**Solutions:**
```bash
# Ubuntu/Debian
apt install tigervnc-viewer

# Fedora/RHEL
dnf install tigervnc

# Arch Linux
pacman -S tigervnc
```

### Browser Not Opening (Browser Mode)

If browser doesn't open automatically:

1. Copy the noVNC URL from output
2. Open manually in browser
3. Or use VNC client: `vncviewer localhost:5900`

### Port Already in Use (Browser/VNC Viewer Mode)

```
Error: bind: address already in use
```

**Solution:** Use different local port:
```bash
pvecli console 240 --local-port 5901
```

### Permission Denied (SSH Mode)

SSH key not copied to VM/container:

```bash
ssh-copy-id root@<vm-ip>
```

### QEMU Guest Agent Not Running (SSH Mode)

Install and enable the agent:

```bash
# Debian/Ubuntu
apt install qemu-guest-agent
systemctl enable --now qemu-guest-agent

# CentOS/RHEL
yum install qemu-guest-agent
systemctl enable --now qemu-guest-agent
```

### Container IP Not Detected (SSH Mode)

Ensure static IP is configured:

```bash
# In Proxmox
pct set 109 -net0 name=eth0,bridge=vmbr0,ip=192.168.99.109/24,gw=192.168.99.1
```

## Use Cases

### 1. Quick Terminal Access

```bash
# Fastest way to access VM terminal
pvecli console 240 -t
```

### 2. Graphical Console

```bash
# Access VM desktop environment
pvecli console 240
```

### 3. Direct SSH to VM

```bash
# SSH directly to VM with IP detection
pvecli console 502 --ssh
```

### 4. Multiple Consoles

```bash
# Open multiple consoles with different ports
pvecli console 240 --local-port 5900 &
pvecli console 241 --local-port 5901 &
pvecli console 242 --local-port 5902 &
```

## Security Considerations

1. **SSH Tunneling**: All VNC traffic is encrypted through SSH tunnel
2. **No Direct VNC**: VNC port is not exposed directly
3. **Key Authentication**: Uses SSH key authentication (no passwords)
4. **Local Only**: VNC is bound to localhost (127.0.0.1)

## Related Commands

- [status](status) - Check VM/container status
- [start](start) - Start VM/container
- [stop](stop) - Stop VM/container
- [info](info) - Show VM/container configuration

## References

- [Proxmox VE API Documentation](https://pve.proxmox.com/pve-docs/api-viewer/)
- [QEMU Guest Agent](https://pve.proxmox.com/wiki/Qemu-guest-agent)
- [LXC Network Configuration](https://pve.proxmox.com/wiki/Linux_Container)
- [noVNC Project](https://novnc.com/)
- [Proxmox VE Console](https://pve.proxmox.com/wiki/Console)
- [QEMU VNC Server](https://www.qemu.org/docs/master/system/vnc-security.html)
