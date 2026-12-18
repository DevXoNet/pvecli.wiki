# pool

Resource pools. Proxmox VE 9.3 can add SDN VNets as pool members.

## Usage

```bash
pvecli pool list
pvecli pool vnet <pool> <zone/vnet>
pvecli pool vnet <pool> <zone/vnet> --remove
```

## Examples

```bash
pvecli pool list -o json
pvecli pool vnet developers lan/app
pvecli pool vnet developers lan/app --remove
```

The network id sent to the API is `vnet/<zone>/<vnet>`. A permission on the pool then applies to that VNet, so users can attach guest NICs to it. Unlike guests, one VNet can belong to several pools.

Adding a VNet does not ask. `--remove` asks first, because pool users lose access:
`Remove VNet lan/app from pool developers (pool users lose access to it)?`. Without a terminal, or with `-o json`/`-o yaml`, it refuses unless `--yes` (`-y`) is given.

## API endpoints

```text
GET /api2/json/pools
PUT /api2/json/pools
```

## Required permissions

- `pool vnet`: `Pool.Allocate` on the pool, and the right to change permissions on the VNet

## See also

- [sdn](sdn) - Create the zone and VNet
- [access](access) - List API tokens
