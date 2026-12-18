# status

Show the state of a VM or container. The node is found automatically.

## Usage

```bash
pvecli status <vmid/ctid>
```

## Output

Text:

```
name: k8s-master
node: node04
status: running
type: qemu
vmid: 230
```

JSON (`-o json`):

```json
{"name": "k8s-master", "node": "node04", "status": "running", "type": "qemu", "vmid": "230"}
```

`status` is the Proxmox VE state, for example `running`, `stopped` or `paused`. `type` is `qemu` or `lxc`.

## Scripts

Read the state from JSON, not from the text output:

```bash
state=$(pvecli -o json status 230 | jq -r .status)
if [ "$state" = "running" ]; then echo "230 is running"; fi
```

A guest that does not exist is an error (exit status 1).

## API Endpoints

- `GET /nodes/{node}/{qemu|lxc}/{vmid}/status/current`

## Required Permissions

- `VM.Audit`

## See Also

- [info](info) - configuration
- [start](start), [stop](stop)
