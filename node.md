# node

Node journal, API access log, APT history, host network, and host firewall.

## Usage

```bash
pvecli node journal [--node node01]
pvecli node access-log [--node node01]
pvecli node apt-history [--node node01]
pvecli node network list
pvecli node network set <iface> --ip-forward --vrf <vrf>
pvecli node firewall get
pvecli node firewall set --nftables
```

`--node` defaults to the first online node.

## Journal

The system journal is returned as one object per entry. Filter by time, priority, syslog identifier, or systemd unit.

```bash
pvecli node journal --node node01 --lastentries 50
pvecli node journal --priority err --service 'pve*'
pvecli node journal --unit pveproxy --since 1734300000
pvecli node journal --structured=false
```

| Flag | Description |
|------|-------------|
| `--structured` | One JSON object per entry (default: true) |
| `--priority` | Syslog priority from `0` (emerg) to `7` (debug) |
| `--service` | Syslog identifier glob |
| `--unit` | systemd unit. The `.service` suffix is implied |
| `--since`, `--until` | Unix epoch bounds |
| `--lastentries` | Last N lines |

## API access log

Reads a page of the `pveproxy` and `spiceproxy` access log, newest requests first. Query values are redacted for every caller except `root@pam`. Pass the previous `next-cursor` as `--cursor` to continue.

```bash
pvecli node access-log --node node01 --limit 100
pvecli node access-log --auth-id root@pam --min-status 400
pvecli node access-log --path /api2/json/nodes --search 10.0.0.20
```

| Flag | Description |
|------|-------------|
| `--since`, `--until` | Unix epoch bounds |
| `--limit` | Maximum requests in the page |
| `--auth-id` | User or API token text |
| `--client` | Client address |
| `--method` | HTTP method |
| `--path` | Request path text |
| `--search` | Match client, user, or path |
| `--cursor` | Continue from a previous page |
| `--min-status`, `--max-status` | HTTP status bounds |

## APT history

```bash
pvecli node apt-history --node node01 --limit 20
pvecli node apt-history --package pve-manager
```

Each transaction includes its package changes and status. `--since` and `--until` are Unix epochs.

## Network

`ip-forward` enables IPv4 forwarding on an interface that receives routed traffic, such as the uplink of an SDN zone with its own VRF. `vrf` assigns the interface to a VRF. Reload the network after the configuration change.

```bash
pvecli node network list --node node01
pvecli node network set vmbr0 --ip-forward --node node01
pvecli node network set vmbr0 --vrf vrf_lan --node node01
pvecli node network reload --node node01
```

## Firewall

The nftables backend remains opt-in. Running guests need a restart after the backend changes. The iptables firewall stays the default.

```bash
pvecli node firewall get --node node01
pvecli node firewall set --nftables --node node01
pvecli node firewall set --enable --nftables --node node01
```

## API endpoints

```text
GET /api2/json/nodes/{node}/journal
GET /api2/json/nodes/{node}/access-log
GET /api2/json/nodes/{node}/apt/history
GET /api2/json/nodes/{node}/network
PUT /api2/json/nodes/{node}/network/{iface}
PUT /api2/json/nodes/{node}/network
GET /api2/json/nodes/{node}/firewall/options
PUT /api2/json/nodes/{node}/firewall/options
```

## See also

- [sdn](sdn) - Zone VRF and fabrics
- [ha](ha) - Node maintenance mode
