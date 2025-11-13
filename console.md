# console

SSH console access to VMs and containers with automatic IP detection.

## Usage

```bash
# Connect to VM/container (auto-detects IP)
pvecli console <vmid>

# With custom SSH settings
pvecli console <vmid> --ssh-user admin --ssh-key ~/.ssh/custom_key --ssh-port 2222
```

### Flags

| Flag | Type | Description |
|------|------|-------------|
| `--ssh-user` | string | SSH user (default: root or from config) |
| `--ssh-key` | string | SSH private key path (default: ~/.ssh/id_rsa or from config) |
| `--ssh-port` | int | SSH port (default: 22 or from config) |

### Examples

```bash
# Connect to VM with Guest Agent
pvecli console 502

# Connect to LXC container
pvecli console 100

# Custom SSH user
pvecli console 502 --ssh-user admin

# Custom SSH key
pvecli console 502 --ssh-key /root/.ssh/custom_key
```

## Features

- **Automatic IP detection** from QEMU Guest Agent (VMs) or network config (containers)
- **Direct SSH connection** to VM/container
- **Fallback to node SSH** if IP detection fails
- **Configurable SSH settings** (user, key, port)
- **Works with both VMs and containers**
- **SSH key authentication**

## How It Works

### Process Flow

1. **Locate VM/container** - Find which node hosts the instance
2. **Get IP address**:
   - For VMs: Query QEMU Guest Agent via `/nodes/{node}/qemu/{vmid}/agent/network-get-interfaces`
   - For containers: Parse IP from network config via `/nodes/{node}/lxc/{vmid}/config`
3. **Connect via SSH** - Use native SSH client to connect
4. **Fallback** - If IP detection fails, connect to node SSH with instructions

### IP Detection

#### For VMs (QEMU Guest Agent)

Requires QEMU Guest Agent installed and running in the VM:

```bash
# Install in VM (Debian/Ubuntu)
apt install qemu-guest-agent
systemctl enable --now qemu-guest-agent

# Install in VM (CentOS/RHEL)
yum install qemu-guest-agent
systemctl enable --now qemu-guest-agent
```

The command queries the agent for network interfaces and extracts the first non-loopback IPv4 address.

#### For Containers (Network Config)

Reads the static IP from the container's `net0` configuration:

```
net0: name=eth0,bridge=vmbr0,ip=192.168.99.100/24,gw=192.168.99.1
```

Note: DHCP-configured containers will fall back to node SSH.

## Examples

### VM with QEMU Guest Agent

```bash
$ pvecli console 502
Locating instance 502...
Getting IP from QEMU Guest Agent...
Found vm 502 with IP 192.168.99.204
Connecting to root@192.168.99.204:22...

Linux vm-502 5.15.0-91-generic #101-Ubuntu SMP
root@vm-502:~#
```

### LXC Container with Static IP

```bash
$ pvecli console 100
Locating instance 100...
Getting IP from container config...
Found ct 100 with IP 192.168.99.35
Connecting to root@192.168.99.35:22...

Linux Python-dev 6.8.4-3-pve #1 SMP PREEMPT_DYNAMIC
root@Python-dev:~#
```

### VM without Guest Agent (Fallback)

```bash
$ pvecli console 100
Locating instance 100...
Getting IP from QEMU Guest Agent...
Could not get vm IP: QEMU guest agent is not running

Falling back to node SSH connection...
After connecting, use:
  qm terminal 100    (for VM console)

Connecting to node node01 (192.168.99.4) as root@192.168.99.4:22...

Linux node01 6.14.11-4-pve #1 SMP PREEMPT_DYNAMIC
root@node01:~# qm terminal 100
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

### For VMs
- QEMU Guest Agent installed and running
- SSH server running in VM
- SSH key authentication configured

### For Containers
- Static IP configured in `net0`
- SSH server running in container
- SSH key authentication configured

### For Fallback (Node SSH)
- SSH access to Proxmox nodes
- SSH key authentication configured on nodes

## Troubleshooting

### Permission Denied (publickey)

SSH key not copied to VM/container:

```bash
ssh-copy-id root@<vm-ip>
```

### QEMU Guest Agent Not Running

Install and enable the agent:

```bash
# Debian/Ubuntu
apt install qemu-guest-agent
systemctl enable --now qemu-guest-agent

# CentOS/RHEL
yum install qemu-guest-agent
systemctl enable --now qemu-guest-agent
```

### Container IP Not Detected

Ensure static IP is configured:

```bash
# In Proxmox
pct set 100 -net0 name=eth0,bridge=vmbr0,ip=192.168.99.100/24,gw=192.168.99.1
```

## References

- [Proxmox VE API Documentation](https://pve.proxmox.com/pve-docs/api-viewer/)
- [QEMU Guest Agent](https://pve.proxmox.com/wiki/Qemu-guest-agent)
- [LXC Network Configuration](https://pve.proxmox.com/wiki/Linux_Container)
