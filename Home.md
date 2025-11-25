Technical documentation for all `pvecli` commands.

## Commands

| Command | Description |
|---------|-------------|
| [agent](agent) | Interact with QEMU Guest Agent |
| [backup](backup) | Create and manage backups |
| [clone](clone) | Clone VM templates (full/linked) |
| [cluster](cluster) | Cluster operations |
| [cluster update](cluster-update) | Update all nodes via SSH |
| [config](config) | Configure pvecli |
| [console](console) | SSH console with IP auto-detection |
| [disk](disk) | Disk management operations |
| [info](info) | Show VM/container configuration |
| [list](list) | List all VMs and containers |
| [lxc](lxc) | LXC container operations and templates |
| [migrate](migrate) | Migrate VM/container to another node |
| [novnc](novnc) | Console access (browser/terminal/VNC) |
| [oci](oci) | OCI image operations (Proxmox VE 9.1+) |
| [reboot](reboot) | Reboot a VM/container |
| [shutdown](shutdown) | Shutdown a VM/container |
| [snapshot](snapshot) | Create and manage snapshots |
| [start](start) | Start a VM/container |
| [status](status) | Check VM/container status |
| [stop](stop) | Stop a VM/container |
| [suspend](suspend-resume) | Suspend and resume VMs |
| [task](task) | Monitor and manage tasks |
| [template](template) | Convert VM to template |
| [top](top) | Real-time monitoring with graphs |


## Authentication

### Single Cluster (Legacy)

Configure API token in `~/.devxo/pve.yaml`:

```yaml
api_url: "https://proxmox.example.com:8006/api2/json"
token_id: "root@pam!cli"
token_secret: "your-secret-here"
```

### Multiple Clusters

Configure multiple environments in `~/.devxo/pve.yaml`:

```yaml
environments:
  prod:
    api_url: "https://pve-prod.example.com:8006/api2/json"
    token_id: "root@pam!prod-token"
    token_secret: "prod-secret"
  dev:
    api_url: "https://pve-dev.example.com:8006/api2/json"
    token_id: "root@pam!dev-token"
    token_secret: "dev-secret"
default_env: prod
```

Use `--env` or `-e` flag to select environment:

```bash
pvecli -e prod list
pvecli -e dev start 100
```

See [config](config) for detailed multi-cluster setup.

## Output Formats

- `json` - Default, machine-readable
- `yaml` - Human-readable
- `text` - Simple key-value pairs
- `table` - Formatted table (use `--table` flag)

## Permissions

| Permission | Required For |
|------------|--------------|
| `VM.Audit` | list, info, status |
| `VM.PowerMgmt` | start, stop |
| `Sys.Audit` | cluster |

---

**Note**: Commands `console`, `novnc`, and `cluster update` use SSH for direct access to nodes/VMs/containers. See their documentation for SSH setup instructions.
