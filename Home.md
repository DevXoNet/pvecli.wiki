Technical documentation for all `pvecli` commands.

## Commands

| Command | Description |
|---------|-------------|
| [access](access) | List API tokens for a user |
| [agent](agent) | Interact with QEMU Guest Agent |
| [backup](backup) | Create and manage backups |
| [ceph](ceph) | Inspect Ceph health, OSDs, pools, flags, and releases |
| [clone](clone) | Clone VM templates (full/linked) |
| [cluster](cluster) | Cluster overview, datacenter options, and next guest ID |
| [cluster update](cluster-update) | Update all nodes via SSH |
| [config](config) | Configure pvecli |
| [console](console) | Console access (browser/terminal/VNC/SSH) |
| [disk](disk) | Disk management operations |
| [guest](guest) | Guest identity, restore, and configuration |
| [ha](ha) | HA affinity rules, maintenance, and migration |
| [info](info) | Show VM/container configuration |
| [list](list) | List all VMs and containers |
| [lxc](lxc) | LXC templates, conversion, and resize |
| [migrate](migrate) | Migrate VM/container to another node |
| [node](node) | Journal, API access log, APT history, network, and firewall |
| [notify](notify) | Notification matchers |
| [oci](oci) | OCI image operations (Proxmox VE 9.1+) |
| [pool](pool) | Resource pools and SDN VNet members |
| [reboot](reboot) | Reboot a VM/container |
| [replication](replication) | Guest storage replication jobs |
| [san](san) | Shared SAN, multipath, and NVMe over Fabrics |
| [sdn](sdn) | SDN zones, VRFs, and fabrics |
| [shutdown](shutdown) | Shutdown a VM/container |
| [snapshot](snapshot) | Create, delete, and roll back snapshots |
| [start](start) | Start a VM/container |
| [status](status) | Check VM/container status |
| [stop](stop) | Stop a VM/container |
| [storage](storage) | Datacenter storage, including NVMe-oF and LVM snapshot chains |
| [suspend](suspend-resume) | Suspend and resume VMs |
| [task](task) | Monitor and manage tasks |
| [template](template) | Convert VM to template |
| [top](top) | Real-time monitoring with graphs |


## Requirements

- Go 1.26.12 or later when building from source
- Proxmox VE 9.3 for the SAN, guest-identity, HA, SDN, and node-log commands
- Proxmox VE cluster with API access
- Proxmox API token with permissions appropriate for the commands used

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

Human-readable `text` output is the default. Use the global `--output`/`-o` flag for structured automation output:

```bash
pvecli cluster                 # human-friendly tables
pvecli cluster -o json         # JSON for automation
pvecli ceph status -o yaml     # YAML
```

The command-line flag overrides `output_format` from `~/.devxo/pve.yaml` for one invocation.

- `text` - Default, human-friendly tables and summaries
- `json` - Structured, machine-readable output
- `yaml` - Structured YAML output

## Permissions

| Permission | Required For |
|------------|--------------|
| `VM.Audit` | list, info, status |
| `VM.PowerMgmt` | start, stop |
| `Sys.Audit` | cluster, Ceph, SAN, journal, and access-log inspection |
| `Sys.Modify` | datacenter options, storage, network, firewall, and maintenance changes |
| `VM.Migrate` | `migrate` and `ha migrate` |
| `SDN.Audit` / `SDN.Allocate` | read or change SDN zones and fabrics |

---

**Note**: Commands `console` and `cluster update` use SSH for direct access to nodes/VMs/containers. See their documentation for SSH setup instructions.
