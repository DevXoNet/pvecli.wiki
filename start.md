# start

Start a VM or container. The node is found automatically.

## Usage

```bash
pvecli start <vmid/ctid> [flags]
```

## Flags

| Flag | Description |
|------|-------------|
| `--timeout` | Seconds to wait for the start task (default 120) |
| `--no-wait` | Return as soon as the task is queued, without checking its result |
| `--sync-time-on-resume` | VMs only: when starting a hibernated VM, override the guest-agent setting that synchronizes the guest clock after the RAM state is restored |

`start` does not ask for confirmation.

## Examples

```bash
pvecli start 230
pvecli start 230 --sync-time-on-resume
pvecli -o json start 230 --timeout 300

for id in 230 500 502; do pvecli start "$id" || echo "start of $id failed"; done
```

## Output

```
VM/CT 230 started successfully
```

With `--no-wait`: `Start of VM/CT 230 queued (task UPID:...)`.

JSON: `{"vmid": "230", "node": "node04", "type": "qemu", "message": "...", "status": "success"}`
(`type` is `qemu` or `lxc`).

The command waits for the Proxmox task. A failed task, for example a missing storage, is an error
with the reason from the task log, and the exit status is 1.

## Errors

| Message | Meaning |
|---------|---------|
| `instance 230 is already running` | Printed to stderr, exit status 1 |
| `Instance 999 not found` | No guest with this ID in the cluster |
| `--sync-time-on-resume applies to VMs only` | The flag was given for a container |
| `task is still running after 120 seconds; follow it with: pvecli task wait <upid>` | Raise `--timeout` or follow the task |

## API Endpoints

- `POST /nodes/{node}/{qemu|lxc}/{vmid}/status/start`
- `GET /nodes/{node}/tasks/{upid}/status`

## Required Permissions

- `VM.PowerMgmt`

## See Also

- [stop](stop), [shutdown](shutdown), [reboot](reboot), [status](status)
