# cluster

Display a human-friendly overview of Proxmox cluster health, resources, mounted storage, and nodes.

## Usage

```bash
pvecli cluster
```

The default `text` output includes:

- cluster health and online/offline node counts;
- running and stopped VM/container counts;
- template count;
- CPU, memory, and storage usage with progress bars;
- mounted PBS, NFS, ZFS, and Ceph RBD storage;
- per-node IP address, state, CPU, memory, and uptime.

## Human-readable output

```bash
pvecli cluster
```

```text
╔════════════════════════════════════════════════════════════════════════════════════════╗
║                          PROXMOX CLUSTER OVERVIEW - production                         ║
╚════════════════════════════════════════════════════════════════════════════════════════╝

  CLUSTER STATUS |       NODES        |       VMS       |   CONTAINERS   | TEMPLATES
-----------------+--------------------+-----------------+----------------+------------
  ✓ Healthy      | 5 online / 5 total | 14 run / 2 stop | 3 run / 1 stop |         8
```

## Structured output for automation

Use the global `--output`/`-o` flag instead of parsing the formatted tables:

```bash
pvecli cluster -o json
pvecli cluster --output yaml
```

The JSON result contains:

- `cluster` - cluster name;
- `health` - status and node counts;
- `instances` - VM, container, and template counts;
- `resources` - CPU, memory, and storage metrics;
- `nodes` - per-node status and resource usage.

Example automation:

```bash
pvecli cluster -o json | jq '.health.status'
pvecli cluster -o json | jq '.nodes[] | select(.status != "online")'
```

## Environment selection

```bash
pvecli cluster -e prod
pvecli cluster --env dev -o json
```

## API endpoints

```text
GET /api2/json/cluster/status
GET /api2/json/cluster/resources
GET /api2/json/nodes
GET /api2/json/nodes/{node}/status
```

## Required permissions

- `Sys.Audit` - View cluster, node, resource, and storage information

## See also

- [ceph](ceph) - Ceph health, OSD, and pool inspection
- [cluster update](cluster-update) - Update nodes through SSH
- [list](list) - List VMs and containers
- [top](top) - Real-time instance monitoring
