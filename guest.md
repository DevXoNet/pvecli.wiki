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
printf '%s\n' "$ROOT_PW" | pvecli guest restore 200 --type lxc --archive local:vztmpl/debian-12.tar.zst \
  --storage local-lvm --node node01 --password-stdin --ssh-public-keys "$(cat ~/.ssh/id_ed25519.pub)"
pvecli guest restore 231 --archive PBS_HomeLAB:backup/vm/230/2026-11-06T14:45:00Z --storage local-lvm --node node01 --no-wait
```

The command waits for the restore task (`--timeout`, default 21600 s = 6 h) and prints
`Guest 230 restored`. With `--no-wait` it prints
`Restore task started; follow it with: pvecli task wait <upid>`. A failed task is an error
(`restore of 230: ...`), exit status 1.

`--force` destroys the current disks of the guest, so it asks first:
`Overwrite guest 230 on node01 with <archive>? Its current disks are destroyed`. Without a terminal,
or with `-o json`/`-o yaml`, it refuses unless `--yes` is given. A restore into a free ID does not ask.

If the guest does not exist, `--node` is required (`--node is required when the guest does not already exist`).
If pvecli cannot check whether it exists, it stops instead of guessing.

| Flag | Description |
|------|-------------|
| `--archive` | Backup archive or container template (required) |
| `--storage` | Target storage |
| `--node` | Node that runs the restore |
| `--type` | `qemu` or `lxc`. Detected when the guest already exists. Defaults to `qemu` |
| `--allow-identity-mismatch` | Overwrite a guest with a backup that belongs to a different guest uid. `force` alone is not enough in 9.3 |
| `--force` | Overwrite an existing guest |
| `--unique` | Assign new MAC addresses and do not adopt the backup guest uid |
| `--password-stdin` | Read the container root password from the first line of stdin (preferred) |
| `--password` | Root password applied to a restored container. Visible in the process list and shell history; use `--password-stdin` |
| `--ssh-public-keys` | OpenSSH public keys applied to a restored container, one key per line |
| `--timeout` | Seconds to wait for the restore task (default 21600) |
| `--no-wait` | Return once the task is queued |
| `-y`, `--yes` | Do not ask for confirmation (`--force`) |

## config

Set guest configuration keys. Repeat `--set` for several keys. Values may themselves contain `=`.
`--node` and `--type` are detected from the guest when omitted.

The command asks first, naming the keys: `Change the configuration of qemu 230 on node04 (machine)?`.
Without a terminal, or with `-o json`/`-o yaml`, it refuses unless `--yes` is given. A change that
needs a restart of the guest is stored as pending by Proxmox VE.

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
- [vm migrate](migrate) - Migration config check and conntrack
- [cluster](cluster) - Cluster id and next guest ID policy
