# list

List the VMs and containers of the cluster, sorted by ID; templates are listed separately.

## Usage

```bash
pvecli list [--node <node>] [--running] [--type vm|ct] [--table]
```

| Flag | Description |
|------|-------------|
| `--node` | Only guests on this node (an unknown node is an error) |
| `--running` | Only running guests |
| `--type` | `vm` or `ct` |
| `--table` | Print a table, whatever the output format |

## Output

Text (default), one line per guest:

```
VMs:
Node: node04, VMID: 230, Type: vm, Name: k8s-master, Status: running, CPU: 2, Mem: 4096MB, Disk: 32GB, CloudInit: YES, Agent: YES

Templates:
Node: node01, VMID: 9000, Type: vm, Name: debian-12-tpl, Status: stopped, CPU: 2, Mem: 2048MB, Disk: 8GB, CloudInit: YES, Agent: YES
```

`--table`:

```
+--------+------+------+------------+---------+-----+---------+----------+-----------+-------+
|  NODE  | VMID | TYPE |    NAME    | STATUS  | CPU | MEM(MB) | DISK(GB) | CLOUDINIT | AGENT |
+--------+------+------+------------+---------+-----+---------+----------+-----------+-------+
| node04 |  230 | vm   | k8s-master | running |   2 |    4096 |       32 | YES       | YES   |
+--------+------+------+------------+---------+-----+---------+----------+-----------+-------+
```

JSON (`-o json`):

```json
{
  "vms": [
    {
      "Node": "node04",
      "VMID": 230,
      "Name": "k8s-master",
      "Status": "running",
      "MaxMem": 4294967296,
      "MaxDisk": 34359738368,
      "CPUs": 2,
      "Type": "vm",
      "Template": false,
      "CloudInit": true,
      "GuestAgent": true
    }
  ],
  "templates": []
}
```

`MaxMem` and `MaxDisk` are bytes. `Type` is `vm` or `ct`.

`CloudInit` is `YES` when a VM has a cloud-init drive. `AGENT`/`GuestAgent` means the guest agent is
**enabled in the VM configuration**, not that it is running. pvecli reads the `enabled` field of
the option in every form Proxmox VE writes: `agent: 1`, `agent: 1,fstrim_cloned_disks=1`,
`agent: enabled=1,type=virtio`. Containers always show `NO` for both.

If a node does not answer, the guests that could be read are still printed, then stderr gets
`Warning: guests of node <node> (<status>): <error> are missing from the list` and
`Warning: the list is incomplete: N node(s) could not be read`, and the exit status is **1**.
Scripts can rely on exit status 0 meaning a complete list.

## Examples

```bash
pvecli list --node node01 --running --type vm
pvecli -o json list | jq '.vms[] | select(.Status == "running") | .VMID'
pvecli -o json list | jq '.vms[] | select(.CPUs > 4) | .Name'
pvecli -o json list | jq '.templates[].VMID'
```

## API Endpoints

- `GET /nodes`
- `GET /nodes/{node}/qemu`, `GET /nodes/{node}/lxc`
- `GET /nodes/{node}/qemu/{vmid}/config` for each VM (template, cloud-init and agent flags)

## Required Permissions

- `VM.Audit`; only guests the token may see are listed

## See Also

- [info](info), [status](status), [top](top)
