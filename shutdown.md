# shutdown

Shut a VM or container down cleanly: the guest OS is asked to power off (ACPI for VMs, or the guest
agent when it is enabled).

## Usage

```bash
pvecli shutdown <vmid/ctid> [flags]
```

## Flags

| Flag | Description |
|------|-------------|
| `--timeout` | Seconds to wait for the shutdown (default 300) |
| `--force` | If the guest has not shut down when the timeout expires, stop it (Proxmox VE `forceStop`) |
| `--no-wait` | Return as soon as the task is queued, without checking its result |
| `-y`, `--yes` | Do not ask for confirmation |

`--force` does **not** stop the guest immediately. It only applies when the clean shutdown times out.
For an immediate hard stop use [stop](stop).

## Confirmation

```
[env prod @ pve1.example.com] Shut down qemu 230 on node04? [y/N]
```

Without a terminal, or with `-o json`/`-o yaml`, the command refuses unless `--yes` is given, and
sends nothing.

## Examples

```bash
pvecli shutdown 230
pvecli shutdown 230 --timeout 600 --force
pvecli -o json shutdown 230 --yes
```

## Output

```
Instance 230 shut down
Instance 230 shut down (forced stop after the timeout)     # with --force
```

JSON:

```json
{
  "action": "shutdown",
  "force": false,
  "message": "Instance 230 shut down",
  "node": "node04",
  "status": "success",
  "type": "qemu",
  "vmid": "230"
}
```

If the guest does not power off in time (and `--force` is not given), the result is an error
`shutdown of 230 did not complete: ...`, exit status 1.

## API Endpoints

- `POST /nodes/{node}/{qemu|lxc}/{vmid}/status/shutdown`
- `GET /nodes/{node}/tasks/{upid}/status`

## Required Permissions

- `VM.PowerMgmt`

## See Also

- [stop](stop), [reboot](reboot), [start](start)
