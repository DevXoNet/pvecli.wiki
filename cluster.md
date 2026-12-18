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
- per-node IP address, state, CPU, memory, and uptime;
- the stable cluster ID printed under the header when the API returns it.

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
- `cluster_id` - random cluster identifier from Proxmox VE 9.3;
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

## Datacenter options

`cluster options` reads `/cluster/options`. `cluster options set` writes the Proxmox VE 9.3 policies. Consent text is base64-encoded before it is sent, because 9.3 ignores a plain-text value.

```bash
pvecli cluster options
pvecli cluster options set --next-id-unique --next-id-enforce --next-id-lower 100 --next-id-upper 1000000
pvecli cluster options set --token-require-expiry --token-max-lifetime 7776000 --token-require-privilege-separation
pvecli cluster options set --consent-text "Authorized use only"
```

| Flag | API field |
|------|-----------|
| `--next-id-lower`, `--next-id-upper` | `next-id` range |
| `--next-id-unique` | suggest only guest IDs that were never used |
| `--next-id-enforce` | reject new guests outside the range, and previously used IDs when unique is set |
| `--token-require-expiry` | new tokens need an expiration date |
| `--token-max-lifetime` | maximum token lifetime in seconds |
| `--token-disallow-expiry-extension` | existing tokens cannot have their expiry extended |
| `--token-allow-extension-on-regenerate` | allow an extension when a token secret is regenerated |
| `--token-default-to-max-lifetime` | tokens created without an expiry receive the maximum lifetime |
| `--token-require-privilege-separation` | new tokens must use privilege separation |
| `--consent-text` | login consent text, stored base64-encoded |
| `--delete` | comma-separated options to remove |

Only flags that are present on the command line are sent. `cluster options set` asks first, naming
the options: `Change cluster-wide options (next-id, user-tokens)?`. Without a terminal, or with
`-o json`/`-o yaml`, it refuses unless `--yes` (`-y`) is given.

## Next guest ID

```bash
pvecli cluster nextid
pvecli cluster nextid 250
```

The second form asks the API to check that `250` is free. The result follows the datacenter next-id policy.

## API endpoints

```text
GET /api2/json/cluster/status
GET /api2/json/cluster/resources
GET /api2/json/nodes
GET /api2/json/nodes/{node}/status
GET /api2/json/cluster/options
PUT /api2/json/cluster/options
GET /api2/json/cluster/nextid
```

## Required permissions

- `Sys.Audit` - View cluster, node, resource, and storage information
- `Sys.Modify` - Change datacenter options

## See also

- [ceph](ceph) - Ceph health, OSD, and pool inspection
- [cluster update](cluster-update) - Update nodes through SSH
- [list](list) - List VMs and containers
- [top](top) - Real-time instance monitoring
