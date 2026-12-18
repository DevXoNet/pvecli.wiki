# node

Node journal, API access log, APT history, host network, and host firewall.

## Usage

```bash
pvecli node journal [--node node01]
pvecli node access-log [--node node01]
pvecli node apt-history [--node node01]
pvecli node network list
pvecli node network set <iface> [--ip-forward] [--vrf <vrf>] --node <node> [--allow-pending] [-y]
pvecli node network reload --node <node> [-y]
pvecli node firewall get
pvecli node firewall set [--enable] [--nftables] --node <node> [-y]
```

The read commands (`journal`, `access-log`, `apt-history`, `network list`, `firewall get`) use the first
online node when `--node` is not given (their `--help` says so). The commands that change a node (`network set`,
`network reload`, `firewall set`) never guess: in a cluster with more than one node they need
`--node` (`--node is required in a cluster with 3 nodes (node01, node02, node03)`).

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
| `--lastentries` | Last N lines (default 100 when no `--since`/`--until` is given) |
| `--limit` | Maximum number of records |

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

`ip-forward` enables IPv4 forwarding on an interface that receives routed traffic, such as the uplink
of an SDN zone with its own VRF. `vrf` assigns the interface to a VRF.

```bash
pvecli node network list --node node01
pvecli node network set vmbr0 --ip-forward --node node01
pvecli node network set vmbr0 --vrf vrf_lan --node node01
pvecli node network reload --node node01
```

### network set

Proxmox VE stages network changes in `/etc/network/interfaces.new`; nothing changes on the host until
`network reload`. `network set`:

1. reads the node's staged changes. If there are any, it refuses (`node node01 already has staged
   network changes that are not applied yet: ...`) and shows them, because the next reload would
   apply them together with yours. Review them in the web UI (System → Network), apply or revert
   them, or pass `--allow-pending` to add your change to them.
2. asks `Stage a change of interface vmbr0 on node01 (ip-forward)? It takes effect with 'node network reload'.`
3. reads the interface and sends it back completely with your change. The Proxmox VE update replaces
   the whole interface, so sending only the changed field would drop its address.
4. reads it again and compares. A field that reads back differently is reported on stderr
   (`Warning: vmbr0 reads back differently (...)`).

The result contains `pending_changes` (the diff `interfaces` → `interfaces.new`), and `mismatch`
and `unverified` (sent fields the API does not report back). Review `pending_changes` before reloading.

Interfaces configured by DHCP or SLAAC are refused, because the update would turn them into
static/manual: `method is "dhcp"; Proxmox VE would change it to static/manual on this update, so pvecli refuses.`

**Limit:** the API has no lock. An edit that someone makes between pvecli's read and its write
is overwritten. The read-back check detects only some of these cases. Do not change the same
node's network from two places at once.

### network reload

Prints the staged diff first (or says there are no staged changes and the reload re-applies the
current configuration), then asks:

```
[env prod @ pve1.example.com] Apply the staged network changes of node node01 (shown above; anything staged after this listing is applied too) and reload its network? Connections may drop [y/N]
```

The reload applies whatever is staged at that moment, including changes made after the listing.

## Firewall

The nftables backend remains opt-in. Running guests need a restart after the backend changes. The iptables firewall stays the default.

`firewall set` asks first: `Change the host firewall of node01 (nftables)? A wrong rule can cut off access to the node.`

```bash
pvecli node firewall get --node node01
pvecli node firewall set --nftables --node node01
pvecli node firewall set --enable --nftables --node node01
```

## Confirmation

`network set`, `network reload` and `firewall set` ask before sending anything. Without a terminal,
or with `-o json`/`-o yaml`, they refuse unless `--yes` (`-y`) is given.

## API endpoints

```text
GET /api2/json/nodes/{node}/journal
GET /api2/json/nodes/{node}/access-log
GET /api2/json/nodes/{node}/apt/history
GET /api2/json/nodes/{node}/network
PUT /api2/json/nodes/{node}/network/{iface}
PUT /api2/json/nodes/{node}/network
GET /api2/json/nodes/{node}/network?type=... (staged changes: attribute "changes")
GET /api2/json/nodes/{node}/network/{iface}
GET /api2/json/nodes/{node}/firewall/options
PUT /api2/json/nodes/{node}/firewall/options
```

## Required permissions

- `journal`, `access-log`: `Sys.Syslog` on the node (access-log query values are shown unredacted only to `root@pam`)
- `apt-history`, `firewall get`: `Sys.Audit` on the node
- `network list`: any user; Proxmox VE returns what the token may see
- `network set/reload`, `firewall set`: `Sys.Modify` on the node

## See also

- [sdn](sdn) - Zone VRF and fabrics
- [ha](ha) - Node maintenance mode
