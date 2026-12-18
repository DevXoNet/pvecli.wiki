# reboot

Reboot a running VM or container: the guest OS is shut down cleanly and started again.

## Usage

```bash
pvecli reboot <vmid/ctid> [flags]
```

## Flags

| Flag | Description |
|------|-------------|
| `--timeout` | Seconds to wait until the guest is running again (default 300) |
| `--no-wait` | Return as soon as the task is queued, without checking its result |
| `-y`, `--yes` | Do not ask for confirmation |

## Confirmation

```
[env prod @ pve1.example.com] Reboot qemu 230 on node04? [y/N]
```

Without a terminal, or with `-o json`/`-o yaml`, the command refuses unless `--yes` is given.

## Examples

```bash
pvecli reboot 230
pvecli -o json reboot 100 --yes
```

## Output

```
Instance 230 rebooted successfully
```

JSON: `{"vmid": "230", "node": "node04", "type": "qemu", "action": "reboot", "message": "...", "status": "success"}`.

The command waits for the reboot task and then until the guest is running again. If it does not come
back in time: `instance 230 shut down for the reboot but is not running again after 5m0s`.

## API Endpoints

- `POST /nodes/{node}/{qemu|lxc}/{vmid}/status/reboot`
- `GET /nodes/{node}/tasks/{upid}/status`, `GET /nodes/{node}/{qemu|lxc}/{vmid}/status/current`

## Required Permissions

- `VM.PowerMgmt`

## See Also

- [shutdown](shutdown), [start](start), [stop](stop)
