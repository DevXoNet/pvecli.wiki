# access

List API tokens for a user. The cluster-wide token policy is configured with [cluster options](cluster).

## Usage

```bash
pvecli access tokens <userid>
```

```bash
pvecli access tokens root@pam
pvecli access tokens root@pam -o json
```

Proxmox VE 9.3 can require an expiration date, cap the token lifetime, refuse expiry extensions, and require privilege separation. Existing tokens stay valid when the policy changes. Configure the policy only after every node is upgraded. An older node ignores it and can drop it when datacenter options are saved there.

```bash
pvecli cluster options set \
  --token-require-expiry \
  --token-max-lifetime 7776000 \
  --token-require-privilege-separation
```

## API endpoints

```text
GET /api2/json/access/users/{userid}/token
PUT /api2/json/cluster/options
```

## See also

- [cluster](cluster) - Datacenter options
- [config](config) - The token this CLI uses
