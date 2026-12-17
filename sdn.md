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
```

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

## See also

- [pool](pool) - Add a VNet to a resource pool
- [node](node) - Assign a host interface to a VRF and enable IPv4 forwarding
