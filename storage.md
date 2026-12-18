# storage

Datacenter storage configuration, including the Proxmox VE 9.3 NVMe-oF type and LVM snapshot chains.

Backup archives on an existing storage are managed with [backup](backup).

## Usage

```bash
pvecli storage list
pvecli storage add <id> --type <type> [flags]
pvecli storage set <id> [flags]
```

## Examples

```bash
pvecli storage list -o json

pvecli storage add nvme-prod --type nvmeof \
  --portals 10.0.0.1:4420,10.0.0.2:4420 \
  --subsysnqn nqn.2014-08.com.example:subsystem1 \
  --content images

pvecli storage add iscsi-san --type iscsi \
  --portal 10.1.0.1 --target iqn.2026-01.com.example:target1 \
  --managed-multipath --content images

pvecli storage add shared-lvm --type lvm --vgname sanvg \
  --base iscsi-san:0.0.1.scsi-LUN --shared \
  --snapshot-as-volume-chain --discard-removed --content images,vm-vol

pvecli storage set shared-lvm --snapshot-as-volume-chain
pvecli storage add plugin-store --type mystorage --option server=10.0.0.8 --option export=/data
```

## Flags

| Flag | Description |
|------|-------------|
| `--type` | Storage type. `nvmeof` is new in 9.3. Any other type string is sent as a third-party plugin |
| `--content` | Allowed content. `vm-vol`, `vm-state`, and `ct-vol` restrict volumes to a guest type and purpose. `images` and `rootdir` keep the previous meaning |
| `--content-dirs` | Directory overrides for content types |
| `--nodes` | Nodes this storage applies to |
| `--path` | Directory path (`dir`) |
| `--portal`, `--target` | iSCSI portal and target |
| `--portals`, `--subsysnqn` | NVMe-oF TCP portals and subsystem NQN |
| `--vgname`, `--thinpool` | LVM volume group and thin pool |
| `--base` | LUN volume ID for shared LVM on iSCSI, Fibre Channel, or NVMe-oF. The LUN must already be a volume on another storage |
| `--shared` | Mark the storage as shared |
| `--snapshot-as-volume-chain` | Allow snapshots as a volume chain. Still opt-in. On LVM it applies to new volumes and cannot be disabled while qcow2 volumes exist |
| `--managed-multipath` | Combine iSCSI LUN paths into one multipath device per LUN |
| `--discard-removed` | TRIM an LVM volume before it is removed (`on-volume-remove=discard=1`) |
| `--wipe-removed` | Zero an LVM volume before it is removed |
| `--option key=value` | Extra plugin property. Repeat the flag |
| `--delete` | Settings to remove when updating |
| `-y`, `--yes` | Do not ask for confirmation (`add`, `set`) |

Required fields when adding a storage:

- `nvmeof` needs `--portals` and `--subsysnqn`;
- `iscsi` needs `--portal` and `--target`;
- `lvm` needs `--vgname`;
- `lvmthin` needs `--vgname` and `--thinpool`;
- `dir` needs `--path`.

Only flags present on the command line are sent. Other missing fields are an error from pvecli
(`iscsi storage requires --portal and --target`) or from Proxmox VE.

## Confirmation

`storage add` and `storage set` ask before sending anything:

```
[env prod @ pve1.example.com] Add nvmeof storage nvme-prod (every node it applies to will use it)? [y/N]
[env prod @ pve1.example.com] Change storage shared-lvm (snapshot-as-volume-chain)? Guests using it may be affected. [y/N]
```

Without a terminal, or with `-o json`/`-o yaml`, they refuse unless `--yes` (`-y`) is given.
`storage list` only reads.

## API endpoints

```text
GET  /api2/json/storage
POST /api2/json/storage
PUT  /api2/json/storage/{storage}
```

## Required permissions

- `storage list`: any user; only storages with `Datastore.Audit` or `Datastore.AllocateSpace` are listed
- `storage add`, `storage set`: `Datastore.Allocate` on `/storage`

## See also

- [san](san) - Path health and multipath entries
- [backup](backup) - List, create, and delete backup archives
