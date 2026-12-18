# vm suspend / vm resume

Pause a running VM and continue it later.

## Usage

```bash
pvecli vm suspend <vmid> [flags]
pvecli vm resume <vmid> [flags]
```

`vm suspend` pauses the VM (Proxmox VE `status/suspend` without `todisk`): the virtual CPUs stop and the
VM keeps its memory on the host. It is **not** hibernation. Nothing is written to disk and no RAM is
freed. `vm resume` lets it continue where it stopped. Containers cannot be suspended this way.

## Flags

### vm suspend

| Flag | Description |
|------|-------------|
| `--no-wait` | Return as soon as the task is queued, without checking its result |
| `--timeout` | Seconds to wait for the task (default 120) |
| `-y`, `--yes` | Do not ask for confirmation |

Suspending interrupts the service in the VM, so the command asks first:

```
[env prod @ pve1.example.com] Suspend (pause) VM 230 on node04? [y/N]
```

Without a terminal, or with `-o json`/`-o yaml`, it refuses unless `--yes` is given.

### vm resume

| Flag | Description |
|------|-------------|
| `--sync-time-on-resume` | Override the guest-agent clock sync for this resume (needs the guest agent enabled; see [agent](agent)) |
| `--no-wait` | Return as soon as the task is queued |
| `--timeout` | Seconds to wait for the task (default 120) |

`vm resume` does not ask.

## Examples

```bash
pvecli vm suspend 230
pvecli vm resume 230 --sync-time-on-resume

# automation
pvecli -o json vm suspend 230 --yes
pvecli -o json vm resume 230
```

Text output:

```
VM 230 suspended successfully
VM 230 resumed successfully
```

JSON output (suspend):

```json
{
  "action": "suspend",
  "message": "VM 230 suspended successfully",
  "node": "node04",
  "status": "success",
  "vmid": "230"
}
```

Both commands wait for the Proxmox task and report a failed task as an error.

## Notes

- Network connections can time out while the VM is paused.
- The guest clock stands still while paused. Use `--sync-time-on-resume` or the guest agent setting to correct it.
- Suspending to disk (hibernation) is not offered by pvecli.

## API Endpoints

- `POST /nodes/{node}/qemu/{vmid}/status/suspend`
- `POST /nodes/{node}/qemu/{vmid}/status/resume`

## See Also

- [start](start), [stop](stop), [shutdown](shutdown), [reboot](reboot)
- [snapshot](snapshot)
