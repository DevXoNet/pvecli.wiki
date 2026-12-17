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

## API endpoints

```text
GET /api2/json/pools
PUT /api2/json/pools
```

## See also

- [sdn](sdn) - Create the zone and VNet
- [access](access) - List API tokens
