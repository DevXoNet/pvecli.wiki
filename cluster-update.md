# cluster update

Update all nodes in the Proxmox cluster via SSH (apt update && apt upgrade -y).

## Usage

```bash
# Check for updates (shows what will be updated)
pvecli cluster update

# Auto-approve and apply updates
pvecli cluster update --yes
pvecli cluster update -y

# With custom SSH settings
pvecli cluster update --ssh-user admin --ssh-key ~/.ssh/custom_key --ssh-port 2222
```

## Features

- Automatic node IP detection from Proxmox API
- SSH-based updates (no API limitations)
- Shows available updates before applying
- Interactive confirmation prompt
- Auto-approve mode with `--yes` flag
- Configurable SSH user, key, and port
- Error handling - continues if one node fails
- Summary report in JSON/YAML/Text format
- Respects output format from config

## Parameters

| Flag | Type | Description |
|------|------|-------------|
| `-y, --yes` | bool | Auto-approve updates without confirmation |
| `--ssh-user` | string | SSH user (default: root or from config) |
| `--ssh-key` | string | SSH private key path (default: ~/.ssh/id_rsa or from config) |
| `--ssh-port` | int | SSH port (default: 22 or from config) |

## How It Works

### Process Flow

1. Get all nodes in cluster via `/api2/json/nodes`
2. Get node IPs from `/cluster/status`
3. For each node via SSH:
   - Run `apt update -qq`
   - Run `apt list --upgradable` to check available updates
   - Display update summary
4. Ask for confirmation (unless `--yes` is used)
5. Apply updates with `apt upgrade -y`
6. Display final summary

### SSH Connection

- Uses native SSH client for better terminal handling
- Supports SSH key authentication
- Configurable user, key path, and port
- Settings can be stored in config file

## Examples

### Check for Updates

```bash
pvecli cluster update
```

Output (JSON format):
```json
{
  "has_updates": true,
  "nodes": [
    {
      "node": "node01",
      "ip": "192.168.99.4",
      "status": "updates_available",
      "updates_count": 5,
      "updates_preview": [
        "proxmox-ve/stable 8.1.0 amd64 [upgradable from: 8.0.2]",
        "pve-kernel-6.5/stable 8.1.0 all [upgradable from: 8.0.4]"
      ]
    },
    {
      "node": "node02",
      "ip": "192.168.99.5",
      "status": "up_to_date"
    }
  ]
}
```

You'll be prompted:
```
Do you want to apply these updates? [y/N]:
```

### Auto-Approve Updates

```bash
pvecli cluster update --yes
```

Skips confirmation and applies updates immediately.

### Text Output Format

```bash
pvecli config set output_format text
pvecli cluster update
```

Output:
```
Found 4 nodes in cluster
SSH User: root
SSH Key: /root/.ssh/id_rsa
SSH Port: 22

Checking for updates on all nodes...
  → node01 (192.168.99.4)... ✓ 5 updates available
  → node02 (192.168.99.5)... ✓ No updates available
  → node03 (192.168.99.6)... ✓ 2 updates available
  → node04 (192.168.99.7)... ✓ No updates available

═══════════════════════════════════════
Updates Summary:
═══════════════════════════════════════

node01 (192.168.99.4): Updates available
  • proxmox-ve/stable 8.1.0 amd64
  • pve-kernel-6.5/stable 8.1.0 all
  ... and 3 more

node03 (192.168.99.6): Updates available
  • pve-firmware/stable 3.9-1 all
  • pve-qemu-kvm/stable 8.1.2-1 amd64

Do you want to apply these updates? [y/N]:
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
output_format: text
```

Then simply run:
```bash
pvecli cluster update
```

### SSH Key Setup

Copy your SSH key to all nodes:

```bash
# For each node
ssh-copy-id root@192.168.99.4
ssh-copy-id root@192.168.99.5
ssh-copy-id root@192.168.99.6
ssh-copy-id root@192.168.99.7
```

Or use the setup wizard:
```bash
pvecli config
```

## Output Formats

The command respects the configured output format:

- **Text** (default) - Interactive progress and human-readable summaries
- **JSON** (`-o json`) - Structured output for automation
- **YAML** (`-o yaml`) - Human-readable structured format
- **Text** - Pretty formatted text output

Change format:
```bash
pvecli config set output_format text
pvecli config set output_format yaml
pvecli config set output_format json
```

## Error Handling

Host keys for the node addresses must already be in `known_hosts`. If SSH cannot check a node and no node has a package list, the command exits with an error instead of reporting the cluster as up to date.

If a node fails during the upgrade and other nodes have updates, the command continues with those nodes:

```json
{
  "nodes": [
    {
      "node": "node01",
      "ip": "192.168.99.4",
      "status": "error",
      "error": "SSH connection failed: connection refused"
    },
    {
      "node": "node02",
      "ip": "192.168.99.5",
      "status": "up_to_date"
    }
  ]
}
```

## Requirements

- SSH access to all Proxmox nodes
- SSH key authentication configured
- `apt` package manager (Debian-based systems)

## References

- [Proxmox VE API Documentation](https://pve.proxmox.com/pve-docs/api-viewer/)
- [Debian APT Documentation](https://wiki.debian.org/Apt)
