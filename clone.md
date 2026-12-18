# vm clone

Create a VM from a VM template. Full clone is the default; a linked clone is optional.

## Usage

```bash
pvecli vm clone <template-vmid> --new-id <vmid> [flags]
```

## Flags

| Flag | Description |
|------|-------------|
| `--new-id` | ID of the new VM (required; must be free) |
| `--name` | Name of the new VM |
| `--description` | Description of the new VM |
| `--pool` | Resource pool |
| `--storage` | Target storage for a full clone |
| `--full` | Full clone (default). `--full=false` makes a linked clone |
| `--start` | Start the new VM when the clone finishes |

The clone is created on the node of the template. There is no target-node option: clone first, then
[vm migrate](migrate) if needed. `vm clone` does not ask for confirmation, because it only adds a VM.

## Full clone vs linked clone

| | Full clone (default) | Linked clone (`--full=false`) |
|---|---|---|
| Disks | independent copy | share the template's base disks |
| Speed and space | slower, full size | fast, small |
| Template can be deleted later | yes | no, while linked clones exist |
| Storage | any, see `--storage` | the template's storage; it must support linked clones |

## Examples

```bash
pvecli vm clone 9005 --new-id 107 --name web-01                         # full clone
pvecli vm clone 9005 --new-id 108 --name web-02 --full=false            # linked clone
pvecli vm clone 9005 --new-id 109 --name web-03 --storage local-lvm --start
pvecli vm clone 9005 --new-id 110 --name web-04 --description "Production web" --pool production

# several clones
for i in 1 2 3; do pvecli vm clone 9005 --new-id $((200 + i)) --name web-0$i; done

# automation (progress goes to stderr, the result to stdout)
pvecli -o json vm clone 9005 --new-id 107 --name web-01
```

## Output

Progress (stderr):

```
Looking for template VM 9005...

╔════════════════════════════════════════╗
║         Cloning VM Template            ║
╚════════════════════════════════════════╝

Template ID:   9005
New VM ID:     107
Name:          web-01
Source Node:   node04
Target Node:   node04
Clone Mode:    full

Cloning VM 9005 -> 107...
Clone task started: UPID:node04:...
Waiting for clone to complete...

✓ VM 9005 cloned successfully to VM 107
```

Result in text mode:

```
╔════════════════════════════════════════╗
║           Clone Complete               ║
╚════════════════════════════════════════╝

New VM ID: 107
Name:      web-01
Node:      node04
Mode:      full clone
Status:    stopped

To start the VM, run:
  pvecli start 107
```

With `-o json` the result is one object with `"status": "success"` and a `message`.

## Errors

| Error | Meaning |
|-------|---------|
| `--new-id is required` | Give the ID of the new VM |
| `new VM ID 107 is already in use` | Pick a free ID (`pvecli cluster nextid`) |
| `cannot check whether VM ID 107 is free: ...` | The cluster could not be asked; nothing was cloned |
| `template VM 9005 not found: ...` | Check the ID with `pvecli list` |
| `VM 9005 is not a template` | Convert it first with [vm template](template) |
| `clone task failed: ...` | Reason from the task log, e.g. not enough space on the storage |

## API Endpoints

- `GET /nodes/{node}/qemu/{vmid}/config`
- `POST /nodes/{node}/qemu/{vmid}/clone`
- `GET /nodes/{node}/tasks/{upid}/status`
- `POST /nodes/{node}/qemu/{vmid}/status/start` (with `--start`)

## Required Permissions

- `VM.Clone` on the template, `VM.Allocate` on the new VM (or on the pool), `Datastore.AllocateSpace` on the storages used, `SDN.Use` on the bridges/VNets used

## See Also

- [template](template) - create templates
- [migrate](migrate) - move the clone to another node
- [list](list), [info](info), [start](start)
