# san

Shared SAN status, iSCSI multipath, and NVMe over Fabrics from Proxmox VE 9.3.

## Usage

```bash
pvecli san status
pvecli san luns [--node node01]
pvecli san iscsi [--node node01]
pvecli san nvmeof status
pvecli san nvmeof controllers
pvecli san nvmeof scan --portal 10.0.0.1
pvecli san multipath list
```

`--node` selects the node. When it is omitted, the first online node is used. `san status` and the multipath commands are cluster-wide.

## Status and LUNs

`san status` reports initiator names and the worst known multipath state of each LUN across the nodes that should see it.

```bash
pvecli san status -o json
pvecli san luns --node node01
```

## iSCSI

`san iscsi` shows the initiator identity. Activating an iSCSI storage discovers new LUNs. Growing an existing LUN still needs a manual rescan on each node (`iscsiadm -m session --rescan`). Proxmox VE 9.3 does not yet provide an API trigger for that rescan.

Enable managed multipath when the storage is created. See [storage](storage).

## NVMe over Fabrics

```bash
pvecli san nvmeof status --node node01
pvecli san nvmeof controllers --node node01
pvecli san nvmeof scan --portal 10.0.0.1:4420 --node node01
```

`--portal` is a discovery address. Without a port, Proxmox tries `8009` and then `4420`. The kernel combines the paths of a namespace and reconnects lost paths.

## Multipath entries

An explicit WWID entry sets an alias, the nodes that assemble the map, and the expected path count. An iSCSI storage with `managed-multipath` does not need an entry unless those extras are required.

```bash
pvecli san multipath list
pvecli san multipath add --wwid 360014053... --alias san-lun1 --nodes node01,node02 --paths-expected 4
pvecli san multipath set 360014053... --alias san-lun1 --paths-expected 2
pvecli san multipath delete 360014053...
pvecli san multipath overrides
pvecli san multipath overrides --set "$(cat multipath-overrides.conf)"
```

| Flag | Description |
|------|-------------|
| `--wwid` | LUN WWID (required for `add`) |
| `--alias` | Multipath map name |
| `--nodes` | Nodes that assemble the map. Empty means all nodes |
| `--no-path-retry` | Action or retry count when every path is down |
| `--paths-expected` | Paths each node should have. Fewer paths are reported as degraded |
| `--delete` | Settings to unset on `set` |
| `--set` | Replacement `multipath.conf` override sections. Omit it to read the current sections |

## API endpoints

```text
GET    /api2/json/cluster/san/status
GET    /api2/json/nodes/{node}/san/luns
GET    /api2/json/nodes/{node}/san/iscsi/status
GET    /api2/json/nodes/{node}/san/nvmeof/status
GET    /api2/json/nodes/{node}/san/nvmeof/controller
GET    /api2/json/nodes/{node}/scan/nvmeof
GET    /api2/json/cluster/multipath/wwid
POST   /api2/json/cluster/multipath/wwid
PUT    /api2/json/cluster/multipath/wwid/{wwid}
DELETE /api2/json/cluster/multipath/wwid/{wwid}
GET    /api2/json/cluster/multipath/overrides
PUT    /api2/json/cluster/multipath/overrides
```

## See also

- [storage](storage) - `nvmeof` storages and iSCSI `managed-multipath`
- [cluster](cluster) - Cluster overview
