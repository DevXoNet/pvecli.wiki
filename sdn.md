# sdn

SDN zones, dedicated VRFs, static routes, and fabric status.

## Usage

```bash
pvecli sdn zones list
pvecli sdn zones create <zone> --type simple --dedicated-vrf --route <route>
pvecli sdn fabrics list
pvecli sdn fabrics neighbors <fabric> [--node node01]
pvecli sdn apply
```

Creating or editing a zone does not publish it. Run `sdn apply` after the change.

## Zones

A simple zone can use its own VRF so its routes stay off the host table and off other zones. Static routes in `--route` are installed in that VRF.

```bash
pvecli sdn zones list
pvecli sdn zones create lan --type simple --dedicated-vrf --route '<static-route>'
pvecli sdn zones update lan --mtu 1500
```

| Flag | Description |
|------|-------------|
| `--type` | Zone type. Default: `simple` |
| `--dedicated-vrf` | Create a VRF for the zone |
| `--route` | Static route installed in the dedicated VRF. The value is the `pve-sdn-static-route` string accepted by the zone API |
| `--bridge` | Bridge for `vlan`, `qinq`, `vxlan`, and `evpn` zones. A `simple` zone rejects it and uses `--dedicated-vrf` and `--route` |
| `--nodes` | Cluster nodes |
| `--ipam` | IPAM plugin |
| `--mtu` | Zone MTU |

## Fabrics

OSPF and BGP fabrics can run inside the VRF of a simple zone. WireGuard status is read per node.

```bash
pvecli sdn fabrics list
pvecli sdn fabrics create wgfabric --protocol wireguard --zone lan --ip-prefix 10.30.0.0/24 --keepalive 25
pvecli sdn fabrics status wgfabric --node node01
pvecli sdn fabrics interfaces wgfabric --node node01
pvecli sdn fabrics neighbors wgfabric --node node01 -o json
```

`sdn fabrics status` combines several reads. If some of them fail, it prints what it could read,
writes `Warning: fabric wgfabric status is incomplete: 1 of 3 parts could not be read: ...` to stderr
and exits with status 1, so scripts do not take partial data for a complete status.

Neighbor records for WireGuard include the endpoint, interface, public key, allowed IPs, latest handshake, and bytes sent and received. Status is `active` after a recent handshake, `down` when keepalive shows the peer is unreachable, and `idle` otherwise.

| Flag | Description |
|------|-------------|
| `--protocol` | `wireguard`, `ospf`, `bgp`, or `openfabric` |
| `--zone` | Simple zone whose VRF contains the fabric |
| `--ip-prefix`, `--ip6-prefix` | Prefixes used for node addresses |
| `--keepalive` | WireGuard persistent keepalive, in seconds |
| `--node` | Node used for status, interfaces, and neighbors |

## Apply

```bash
pvecli sdn apply
pvecli sdn apply --yes
```

`sdn apply` publishes all pending SDN changes on every node, including changes that others staged.
It asks first: `Apply the pending SDN configuration on all nodes?`. Without a terminal, or with
`-o json`/`-o yaml`, it refuses unless `--yes` (`-y`) is given. `zones create/update` and
`fabrics create` only stage changes and do not ask.

## API endpoints

```text
GET  /api2/json/cluster/sdn/zones
POST /api2/json/cluster/sdn/zones
PUT  /api2/json/cluster/sdn/zones/{zone}
GET  /api2/json/cluster/sdn/fabrics/all
POST /api2/json/cluster/sdn/fabrics/fabric
GET  /api2/json/nodes/{node}/sdn/fabrics/{fabric}
GET  /api2/json/nodes/{node}/sdn/fabrics/{fabric}/interfaces
GET  /api2/json/nodes/{node}/sdn/fabrics/{fabric}/neighbors
PUT  /api2/json/cluster/sdn
```

## Required permissions

- Read: `SDN.Audit` (or `SDN.Allocate`) on the zone/fabric
- Zones, fabrics and apply: `SDN.Allocate`. Static routes also need `Sys.Modify` on every node of the
  zone; assigning a fabric to a VRF zone needs `SDN.Use` or `SDN.Allocate` on that zone

## See also

- [pool](pool) - Add a VNet to a resource pool
- [node](node) - Assign a host interface to a VRF and enable IPv4 forwarding
