# stop

Hard-stop a VM or container immediately, like pulling the power. Use [shutdown](shutdown) for a
clean shutdown of the guest OS.

## Usage

```bash
pvecli stop <vmid/ctid> [flags]
```

## Flags

| Flag | Description |
|------|-------------|
| `--timeout` | Seconds to wait for the stop task (default 120) |
| `--no-wait` | Return as soon as the task is queued, without checking its result |
| `-y`, `--yes` | Do not ask for confirmation |

## Confirmation

```
[env prod @ pve1.example.com] Hard-stop qemu 230 on node04 (like pulling the power; use 'shutdown' for a clean stop)? [y/N]
```

Without a terminal, or with `-o json`/`-o yaml`, the command refuses unless `--yes` is given, and
sends nothing.

## Examples

```bash
pvecli stop 230
pvecli -o json stop 230 --yes
```

## Output

```
VM/CT 230 stopped successfully
```

With `--no-wait`: `Stop of VM/CT 230 queued (task UPID:...)`. A failed task is an error, exit status 1.

## Errors

| Message | Meaning |
|---------|---------|
| `instance 230 is not running` | Printed to stderr, exit status 1 |
| `Instance 999 not found` | No guest with this ID |
| `not confirmed: ...` | No terminal and no `--yes` |

## Notes

- Unsaved data in the guest is lost; file systems may need a check at the next boot.

## API Endpoints

- `POST /nodes/{node}/{qemu|lxc}/{vmid}/status/stop`
- `GET /nodes/{node}/tasks/{upid}/status`

## Required Permissions

- `VM.PowerMgmt`

## See Also

- [shutdown](shutdown), [start](start), [status](status)
