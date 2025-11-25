# novnc

Open console access to VMs and LXC containers with multiple access modes.

## Overview

The `novnc` command provides flexible console access to VMs and containers through three different modes:

1. **Browser mode** (default): Opens noVNC web console via SSH tunnel
2. **Terminal mode**: Direct terminal access via SSH (qm terminal for VMs, pct enter for LXC)
3. **VNC Viewer mode**: Opens native VNC client application

The command automatically detects which node hosts the instance and establishes the appropriate connection.

## Usage

```bash
pvecli novnc <vmid> [flags]
```

### Flags

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--terminal` | `-t` | bool | false | Open terminal directly (no VNC) |
| `--vncviewer` | `-v` | bool | false | Open VNC viewer client |
| `--browser` | `-b` | bool | true | Open browser automatically (browser mode) |
| `--local-port` | `-l` | int | 5900 | Local port for SSH tunnel |
| `--remote-port` | `-r` | int | auto | Remote VNC port (auto-detected) |

## Modes

### 1. Browser Mode (Default)

Opens noVNC web console in your browser via SSH tunnel.

```bash
# Open browser console
pvecli novnc 240

# Tunnel only, no browser
pvecli novnc 240 --browser=false

# Custom local port
pvecli novnc 240 --local-port 12345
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
pvecli novnc 240 --terminal
pvecli novnc 240 -t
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
pvecli novnc 240 --vncviewer
pvecli novnc 240 -v
```

**Supported VNC clients:**
- vncviewer (TightVNC)
- vinagre (GNOME)
- krdc (KDE)
- remmina

**Exit:** Press `Ctrl+C` to close the tunnel

## Examples

### Basic Usage

```bash
# Browser mode (default)
pvecli novnc 240

# Terminal mode for quick access
pvecli novnc 240 -t

# VNC viewer mode
pvecli novnc 240 -v
```

### Browser Mode Example

```bash
$ pvecli novnc 240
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
$ pvecli novnc 240 --terminal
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
$ pvecli novnc 100 --terminal
Locating instance 100...
Found Container 100 on node node01 (192.168.99.4)
Opening terminal console via SSH...

╔══════════════════════════════════════════════════════════╗
║  HOW TO EXIT:                                            ║
║  Type 'exit' or press Ctrl+D                             ║
║  Then type 'exit' to close SSH                           ║
╚══════════════════════════════════════════════════════════╝

root@container:~#
```

### VNC Viewer Mode Example

```bash
$ pvecli novnc 240 --vncviewer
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

## Configuration

### SSH Settings

SSH settings are read from your environment configuration in `~/.devxo/pve.yaml`:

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

### SSH Key Setup

Ensure SSH keys are configured on Proxmox nodes:

```bash
# Copy SSH key to nodes
ssh-copy-id root@node01
ssh-copy-id root@node02
ssh-copy-id root@node03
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

## VNC Port Calculation

Proxmox VMs use VNC for console access:

- **Default VNC port**: 5900 + display number
- **Display 0**: Port 5900 (most common)
- **Display 1**: Port 5901
- **Display 2**: Port 5902

The command auto-detects the display number from VM configuration.

## Troubleshooting

### SSH Connection Failed

```
Error: failed to start SSH tunnel: ...
```

**Solutions:**
1. Verify SSH key is configured: `ssh root@node01`
2. Check SSH settings in config: `~/.devxo/pve.yaml`
3. Ensure SSH service is running on nodes

### LXC Console Access Failed

```
⚠️  LXC console access failed (common issue with unprivileged containers)
💡 Try using browser mode instead:
   ./pvecli novnc 100
```

**Solutions:**
1. Use browser mode: `pvecli novnc 100` (without --terminal)
2. SSH to node and run: `pct enter 100`
3. Use `pvecli console 100` for SSH access

### VNC Viewer Not Found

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

### Browser Not Opening

If browser doesn't open automatically:

1. Copy the noVNC URL from output
2. Open manually in browser
3. Or use VNC client: `vncviewer localhost:5900`

### Port Already in Use

```
Error: bind: address already in use
```

**Solution:** Use different local port:
```bash
pvecli novnc 240 --local-port 5901
```

## Comparison with Console Command

| Feature | novnc | console |
|---------|-------|---------|
| Access Method | VNC/Terminal | SSH only |
| VM Support | Yes (VNC) | Yes (via node) |
| LXC Support | Yes (VNC/Terminal) | Yes (direct SSH) |
| Browser Mode | Yes | No |
| Terminal Mode | Yes | N/A (always terminal) |
| VNC Viewer | Yes | No |
| IP Detection | No (uses VNC) | Yes (Guest Agent) |

**When to use novnc:**
- Need graphical console access
- Want browser-based console
- Prefer VNC viewer
- Quick terminal access

**When to use console:**
- Need direct SSH to VM/container
- Want IP-based connection
- Guest Agent is available

## Use Cases

### 1. Quick Terminal Access

```bash
# Fastest way to access VM terminal
pvecli novnc 240 -t
```

### 2. Graphical Console

```bash
# Access VM desktop environment
pvecli novnc 240
```

### 3. Remote Support

```bash
# Share noVNC URL for remote support
pvecli novnc 240 --browser=false
# Share the URL with support team
```

### 4. Multiple Consoles

```bash
# Open multiple consoles with different ports
pvecli novnc 240 --local-port 5900 &
pvecli novnc 241 --local-port 5901 &
pvecli novnc 242 --local-port 5902 &
```

## Security Considerations

1. **SSH Tunneling**: All VNC traffic is encrypted through SSH tunnel
2. **No Direct VNC**: VNC port is not exposed directly
3. **Key Authentication**: Uses SSH key authentication (no passwords)
4. **Local Only**: VNC is bound to localhost (127.0.0.1)

## Related Commands

- [console](console) - SSH console with IP auto-detection
- [status](status) - Check VM/container status
- [start](start) - Start VM/container
- [stop](stop) - Stop VM/container

## References

- [noVNC Project](https://novnc.com/)
- [Proxmox VE Console](https://pve.proxmox.com/wiki/Console)
- [QEMU VNC Server](https://www.qemu.org/docs/master/system/vnc-security.html)
