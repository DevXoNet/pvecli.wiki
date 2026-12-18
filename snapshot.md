# snapshot

Create, list, delete and roll back snapshots of VMs and containers. The node is found automatically.

## Usage

```bash
pvecli snapshot <vmid> --name <name> [--description <text>] [--no-ram] [--timeout <s>]
pvecli snapshot list <vmid>
pvecli snapshot del <vmid> --name <name> [-y]
pvecli snapshot rollback <vmid> --name <name> [--sync-time-on-resume] [-y]
```

Snapshots live on the guest's own storage. They are for quick rollbacks, not a replacement for
[backups](backup).

## Create

| Flag | Description |
|------|-------------|
| `--name` | Snapshot name (required) |
| `--description` | Description |
| `--no-ram` | Do not include the RAM state. Required when the guest is stopped |
| `--timeout` | Seconds to wait for the task (default 300) |

For a running VM, the RAM state is included by default (`vmstate=1`), so a rollback continues the VM
where it was. Containers have no RAM state. Creating a snapshot only adds data and does not ask
for confirmation.

```bash
pvecli snapshot 230 --name before-upgrade --description "Before kernel upgrade"
pvecli snapshot 114 --name disk-only --no-ram
pvecli -o json snapshot 230 --name pre-deploy
```

Text output: `Snapshot 'before-upgrade' created successfully`. JSON:

```json
{
  "description": "Before kernel upgrade",
  "message": "Snapshot 'before-upgrade' created successfully",
  "node": "node04",
  "snapshot": "before-upgrade",
  "status": "success",
  "task_id": "UPID:node04:...:qmsnapshot:230:...",
  "type": "qemu",
  "vmid": "230"
}
```

## List

```bash
pvecli snapshot list 230
pvecli -o json snapshot list 230
```

The output has one row per snapshot, oldest first, with `name`, `parent`, `description`, `created`
(RFC 3339), `snaptime` and `vmstate` (RAM state included). The `current` pseudo-entry is not shown.

## Delete

```bash
pvecli snapshot del 230 --name before-upgrade
pvecli -o json snapshot del 230 --name before-upgrade --yes
```

It asks first: `[env prod @ pve1.example.com] Delete snapshot "before-upgrade" of guest 230? [y/N]`.
Text output: `Snapshot 'before-upgrade' deleted successfully`.

## Roll back

```bash
pvecli snapshot rollback 230 --name before-upgrade
pvecli snapshot rollback 230 --name before-upgrade --sync-time-on-resume
```

All changes made since the snapshot are lost, so it asks first:
`Roll guest 230 back to snapshot "before-upgrade"? Changes made since the snapshot are lost`.
`--sync-time-on-resume` overrides the guest-agent clock sync after a rollback that includes RAM.
Text output: `Guest 230 rolled back to snapshot 'before-upgrade'`.

## Confirmation and automation

`snapshot del` and `snapshot rollback` refuse without a terminal, or with `-o json`/`-o yaml`, unless
`--yes` is given. They send nothing in that case.

All commands wait for the Proxmox task. A failed task is an error with the reason from the task log
(exit status 1), for example `snapshot pre-deploy failed: ...`. If the task is still running when
`--timeout` expires, the message names the task id to follow with `pvecli task wait <upid>`.

## Errors

| Message | Meaning |
|---------|---------|
| `required flag(s) "name" not set` | `--name` is missing |
| `snapshot <name> failed: ...` | The task failed, e.g. the name exists already, or RAM state for a stopped guest (use `--no-ram`) |
| `snapshot <name> delete failed: ...` | E.g. the snapshot does not exist |
| `not confirmed: ...` | No terminal and no `--yes` |

In `-o json` mode errors are printed as `{"error": "..."}`.

## API Endpoints

- `GET|POST /nodes/{node}/{qemu|lxc}/{vmid}/snapshot`
- `DELETE /nodes/{node}/{qemu|lxc}/{vmid}/snapshot/{snapname}`
- `POST /nodes/{node}/{qemu|lxc}/{vmid}/snapshot/{snapname}/rollback`
- `GET /nodes/{node}/tasks/{upid}/status`

## Required Permissions

- `VM.Snapshot` on the guest; for rollback `VM.Snapshot` or `VM.Snapshot.Rollback`

## See Also

- [backup](backup) - long-term copies
- [task](task) - `task wait`, `task log`
- [Proxmox VE: Snapshots](https://pve.proxmox.com/wiki/Live_Snapshots)
