# guest

Guest identity, restore, and configuration added for Proxmox VE 9.3.

## Usage

```bash
pvecli guest identity <vmid>
pvecli guest restore <vmid> --archive <file> [flags]
pvecli guest config <vmid> --set key=value
```

## identity

Each guest has a `uid` that stays the same across migration, snapshot rollback, backup, and restore, even when the VMID changes. The cluster has its own id, returned by `/cluster/status`.

```bash
pvecli guest identity 230
pvecli guest identity 230 -o json
```

JSON fields:

- `uid` - stable guest identifier, taken from the current status when it is present, otherwise from the configuration or its `meta` value. A container's `name` is its hostname;
- `cluster` - cluster id;
- `config` - full guest configuration;
- `status` - current power state.

Existing guests receive a `uid` the first time a Proxmox VE 9.3 node writes their configuration.

## restore

Restore a VM from a `.vma` archive or a container from a backup or template. When the guest already exists, the node and type are detected. Otherwise pass `--node`.

```bash
pvecli guest restore 230 --archive /mnt/backup/vzdump-qemu-230.vma.zst --storage local-lvm --node node01
pvecli guest restore 230 --archive backup.vma --storage local-lvm --allow-identity-mismatch --force
pvecli guest restore 200 --type lxc --archive local:vztmpl/debian-12.tar.zst --storage local-lvm --node node01 --password 'secret' --ssh-public-keys "$(cat ~/.ssh/id_ed25519.pub)"
```

| Flag | Description |
|------|-------------|
| `--archive` | Backup archive or container template (required) |
| `--storage` | Target storage |
| `--node` | Node that runs the restore |
| `--type` | `qemu` or `lxc`. Detected when the guest already exists. Defaults to `qemu` |
| `--allow-identity-mismatch` | Overwrite a guest with a backup that belongs to a different guest uid. `force` alone is not enough in 9.3 |
| `--force` | Overwrite an existing guest |
| `--unique` | Assign new MAC addresses and do not adopt the backup guest uid |
| `--password` | Root password applied to a restored container |
| `--ssh-public-keys` | OpenSSH public keys applied to a restored container, one key per line |

## config

Set guest configuration keys. Repeat `--set` for several keys. Values may themselves contain `=`.

```bash
pvecli guest config 230 --set machine=11.0+pve2
pvecli guest config 230 --set agent=enabled=1,sync-time-on-resume=1
pvecli guest config 230 --set net0=virtio,bridge=vmbr0,host-tunnel=0
pvecli guest config 200 --type lxc --set features=nesting=1,mknod=1
```

Proxmox VE 9.3 uses these keys as follows:

- `machine=11.0+pve2` avoids the Windows VBS freeze on machine `11.0` and `11.0+pve1`. New Windows VMs already use an unaffected version.
- `host-tunnel=0` is the default for new VM NICs. Set `host-tunnel=1` on a NIC to turn host UDP tunnel offload back on.
- `sync-time-on-resume=1` asks the guest agent to correct the clock after resume, hibernation, snapshot, live migration, suspend-mode backup, and RAM rollback.
- `mknod=1` is a supported container feature. It is no longer marked experimental.

## API endpoints

```text
GET  /api2/json/nodes/{node}/qemu/{vmid}/config
GET  /api2/json/nodes/{node}/lxc/{vmid}/config
GET  /api2/json/nodes/{node}/{type}/{vmid}/status/current
GET  /api2/json/cluster/status
POST /api2/json/nodes/{node}/qemu
POST /api2/json/nodes/{node}/lxc
PUT  /api2/json/nodes/{node}/{type}/{vmid}/config
```

## See also

- [agent](agent) - Read the guest clock
- [start](start) - Clock sync when starting a hibernated VM
- [migrate](migrate) - Migration config check and conntrack
- [cluster](cluster) - Cluster id and next guest ID policy
