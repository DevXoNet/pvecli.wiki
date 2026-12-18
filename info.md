# info

Show the configuration of a VM or container. The node is found automatically.

## Usage

```bash
pvecli info <vmid/ctid>
```

The result is the guest configuration as Proxmox VE returns it (`GET .../config`): the same keys as in
`qm config` / `pct config`, for example `name`, `memory`, `cores`, `sockets`, `scsi0`, `net0`,
`agent`, `template`, `digest`. Runtime values such as the state or uptime are not part of the
configuration; use [status](status) or [list](list) for those.

## Output

Text (`key: value`, sorted):

```
agent: 1,fstrim_cloned_disks=1
boot: order=scsi0;net0
cores: 2
digest: 3f6a...
memory: 4096
name: k8s-master
net0: virtio=BC:24:11:00:00:01,bridge=vmbr0
scsi0: local-lvm:vm-230-disk-0,size=32G
...
```

JSON:

```bash
pvecli -o json info 230
```

```json
{
  "agent": "1,fstrim_cloned_disks=1",
  "cores": 2,
  "memory": 4096,
  "name": "k8s-master",
  "scsi0": "local-lvm:vm-230-disk-0,size=32G"
}
```

`memory` is in MiB, as in the Proxmox VE configuration. `template` is present (`1`) only for templates.

## Examples

```bash
pvecli -o json info 230 | jq '.memory'
pvecli -o json info 230 | jq -r '.template // 0'     # 1 for a template
pvecli -o json info 200 | jq -r '.hostname'          # container
```

## API Endpoints

- `GET /nodes`, `GET /nodes/{node}/{qemu|lxc}` (to find the node), then
- `GET /nodes/{node}/{qemu|lxc}/{vmid}/config`

## Required Permissions

- `VM.Audit`

## See Also

- [status](status) - state
- [guest](guest) - `guest identity`, `guest config`
- [list](list)
