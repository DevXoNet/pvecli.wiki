# ceph

Inspect Ceph cluster health and resources through the Proxmox REST API. All Ceph commands are read-only and do not require SSH access.

## Usage

```bash
pvecli ceph health
pvecli ceph status
pvecli ceph osd
pvecli ceph pools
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
