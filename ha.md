# ha

HA affinity rules, node maintenance, and HA migration.

## Usage

```bash
pvecli ha rules list
pvecli ha rules create <rule> --type node-affinity --affinity negative --nodes node03 --resources vm:230
pvecli ha maintenance <node> enable
pvecli ha migrate <sid> --target <node>
```

## Rules

A node-affinity rule places resources on the listed nodes (`positive`) or on any node except the listed ones (`negative`). A resource-affinity rule keeps resources together (`positive`) or apart (`negative`).

```bash
pvecli ha rules list
pvecli ha rules list --type node-affinity --resource vm:230

pvecli ha rules create avoid-node03 \
  --type node-affinity \
  --affinity negative \
  --nodes node03 \
  --resources vm:230,ct:231 \
  --strict

pvecli ha rules create keep-apart \
  --type resource-affinity \
  --affinity negative \
  --resources vm:230,vm:231

pvecli ha rules update avoid-node03 --comment "Keep the database off node03"
pvecli ha rules delete avoid-node03
```

| Flag | Description |
|------|-------------|
| `--type` | `node-affinity` or `resource-affinity` |
| `--affinity` | `positive` or `negative` |
| `--nodes` | Nodes with optional priority, for example `node01:2,node02:1` |
| `--resources` | Resources such as `vm:230,ct:231` |
| `--strict` | Stop the resource when no allowed node is available |
| `--disable` | Leave the rule disabled |
| `--comment` | Description |

`ha rules update` keeps the rule's current type when `--type` is omitted, so a comment-only change is valid.

`--strict` matters for positive node affinity. A strict rule stops the resource when none of its nodes are available. A non-strict rule prefers those nodes and may run elsewhere.

## Maintenance

Request or lift HA maintenance mode for one node. Select the node's `lrm` entry in the web UI for the same action.

```bash
pvecli ha maintenance node01 enable
pvecli ha maintenance node01 disable
```

## Migrate

Ask the HA manager to migrate a resource. `--with-conntrack-state` moves conntrack entries for a running VM. `--skip-config-check` skips the check that the target can parse the guest configuration.

```bash
pvecli ha migrate vm:230 --target node02 --with-conntrack-state
pvecli ha migrate 230 --target node02 --skip-config-check
```

A direct guest migration that does not go through HA uses [vm migrate](migrate). The resource ID is
`vm:<id>`, `ct:<id>` or a plain guest ID.

## Confirmation

These commands ask before sending anything, because HA may move or stop guests:

| Command | Question |
|---------|----------|
| `ha rules create` | `Create HA rule avoid-node03 (node-affinity)? HA may move guests to satisfy it.` |
| `ha rules update` | `Change HA rule avoid-node03 (comment)? HA may move guests to satisfy it.` |
| `ha rules delete` | `Delete HA rule avoid-node03?` |
| `ha migrate` | `Move HA resource vm:230 to node02?` |
| `ha maintenance <node> enable` | `Put node node01 into HA maintenance? HA guests are migrated away` |

`ha maintenance <node> disable` and `ha rules list` do not ask. Without a terminal, or with
`-o json`/`-o yaml`, the commands above refuse unless `--yes` (`-y`) is given.

`ha maintenance` and `ha migrate` return when Proxmox VE has accepted the request. The HA manager
moves the guests afterwards; follow it with `ha-manager status` on a node or in the web UI.

## Required permissions

- `ha rules list`: `Sys.Audit` on `/`
- `ha rules create/update/delete`, `ha migrate`: `Sys.Console` on `/`
- `ha maintenance`: `Sys.Modify` on `/`

## API endpoints

```text
GET    /api2/json/cluster/ha/rules
POST   /api2/json/cluster/ha/rules
PUT    /api2/json/cluster/ha/rules/{rule}
DELETE /api2/json/cluster/ha/rules/{rule}
PUT    /api2/json/nodes/{node}/maintenance
POST   /api2/json/cluster/ha/resources/{sid}/migrate
```

## See also

- [vm migrate](migrate) - Guest migration outside the HA manager
- [cluster update](cluster-update) - `--maintenance` during upgrades
- [cluster](cluster) - Cluster health
