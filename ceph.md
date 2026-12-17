# ceph

Inspect Ceph cluster health and resources through the Proxmox REST API. All Ceph commands are read-only and do not require SSH access.

## Usage

```bash
pvecli ceph health
pvecli ceph status
pvecli ceph osd
pvecli ceph pools
pvecli ceph flags
pvecli ceph flag noautoscale set
pvecli ceph releases
pvecli ceph restart --service osd --dry-run
```

By default, `pvecli` tries online Proxmox nodes until it finds one with an available Ceph API. Select a node explicitly when needed:

```bash
pvecli ceph status --node node1
```

## Human and automation output

Ceph commands display compact human-readable tables by default:

```bash
pvecli ceph health
```

```text
CEPH HEALTH - node2

+-------------+--------+-------+
|   STATUS    | CHECKS | MUTES |
+-------------+--------+-------+
| ✓ HEALTH_OK |      0 |     0 |
+-------------+--------+-------+
```

Use the global output flag for automation:

```bash
pvecli ceph health -o json
pvecli ceph status --output json
pvecli ceph osd -o yaml
```

## Commands

### `ceph health`

Shows the Ceph health state, active health checks, and muted warnings.

```bash
pvecli ceph health
```

Typical states are `HEALTH_OK`, `HEALTH_WARN`, and `HEALTH_ERR`.

### `ceph status`

Shows a concise cluster summary:

- health state;
- MON quorum and member names;
- OSD `up`, `in`, and total counts;
- placement group count and state;
- total and used capacity.

```bash
pvecli ceph status
```

For the complete Proxmox API response, request JSON or YAML:

```bash
pvecli ceph status -o json
```

### `ceph osd`

Shows the OSD topology and operational state:

- OSD name and host;
- `up`/`down` state;
- `in`/`out` state;
- device class;
- used and total space;
- assigned PG count;
- Ceph version.

```bash
pvecli ceph osd
```

An OSD can be `down` and `out` while the overall cluster remains `HEALTH_OK` when all placement groups are clean and sufficiently replicated.

### `ceph pools`

Lists Ceph pools with:

- pool type;
- replication `size` and `min_size`;
- placement group count;
- autoscaler mode;
- used capacity and usage percentage.

```bash
pvecli ceph pools
```

### `ceph flags` and `ceph flag`

Proxmox VE 9.3 exposes the Ceph global flags, including `noautoscale`. Set that flag before a Tentacle-to-Umbrella upgrade so the PG autoscaler does not split pools while mixed versions are running.

```bash
pvecli ceph flags
pvecli ceph flag noautoscale set
pvecli ceph flag noautoscale unset
```

`flag` accepts `set` or `unset` and calls `PUT /cluster/ceph/flags/{flag}`.

### `ceph releases`

Lists the Ceph releases that can be installed on a node, including Umbrella when the cluster offers it.

```bash
pvecli ceph releases
pvecli ceph releases --node node1
```

### `ceph restart`

Rolling restart. A node-scoped run restarts OSDs on `--node`. A cluster-wide run needs `--service` (`mon`, `mgr`, `mds`, or `osd`).

```bash
pvecli ceph restart --node node1 --dry-run
pvecli ceph restart --node node1 --only-outdated
pvecli ceph restart --node node1 --resume
pvecli ceph restart --service mon --dry-run
```

| Flag | Description |
|------|-------------|
| `--service` | Cluster-wide daemon type |
| `--only-outdated` | Restart OSDs whose running version differs from the installed binary |
| `--dry-run` | Print the plan without restarting |
| `--resume` | Resume an interrupted per-node OSD restart |

The guided Ceph service-key rotation helper has no separate API endpoint. Rotate keys on the node with the Ceph tools.

## Flags

| Flag | Description |
|------|-------------|
| `--node <name>` | Query a specific Proxmox node instead of auto-detection |
| `--output, -o <format>` | Select `text`, `json`, or `yaml` output |
| `--env, -e <name>` | Select a configured Proxmox environment |
| `--debug, -d` | Enable debug request output |

## API endpoints

```text
GET /api2/json/nodes/{node}/ceph/status
GET /api2/json/nodes/{node}/ceph/osd
GET /api2/json/nodes/{node}/ceph/pool
GET /api2/json/cluster/ceph/flags
PUT /api2/json/cluster/ceph/flags/{flag}
POST /api2/json/cluster/ceph/restart-bulk
POST /api2/json/nodes/{node}/ceph/restart-bulk
GET /api2/json/nodes/{node}/ceph/releases
```

## Required permissions

The API token needs sufficient read-only Ceph and node audit permissions. `Sys.Audit` is normally required to inspect cluster and Ceph status.

## Troubleshooting

### Ceph API unavailable

```text
Ceph API unavailable on checked nodes
```

Verify that:

1. Ceph is configured on the cluster;
2. at least one Proxmox node is online and reachable;
3. the API token has audit permissions;
4. the selected `--node` participates in or can query the Ceph cluster.

### JSON shown instead of tables

Check the configured and command-specific output formats:

```bash
pvecli config get output_format
pvecli config set output_format text
pvecli ceph health -o text
```

## See also

- [cluster](cluster) - Cluster, node, resource, and mounted storage overview
- [config](config) - API environments and output configuration
