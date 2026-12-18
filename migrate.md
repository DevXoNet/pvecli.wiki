# vm migrate

Migrate a VM or container to another node in the cluster.

## Usage

```bash
pvecli vm migrate <vmid/ctid> --target <node> [flags]
```

The command lives under `vm`, but it also migrates containers. The current node and the guest type are found automatically.

## Flags

| Flag | Description |
|------|-------------|
| `--target <node>` | Target node (required) |
| `--online` | Live migration of a running VM |
| `--restart` | Containers: stop a running container, migrate it and start it again (containers cannot be migrated live) |
| `--wait` | Wait until the migration task finishes (default: return when the task is queued) |
| `--timeout <seconds>` | Seconds to wait with `--wait` (default 600) |
| `--skip-config-check` | Skip the Proxmox VE 9.3 check that the target can parse the guest configuration. Settings the target does not understand can be dropped. |
| `--with-conntrack-state` | Migrate conntrack entries of a running VM |
| `-y`, `--yes` | Do not ask for confirmation |

For an HA-managed guest, use `ha migrate`, which passes the same two 9.3 options to the HA manager. See [ha](ha).

## Confirmation

The command asks before it sends anything, for example:

```
[env prod @ pve1.example.com] Migrate qemu 230 from node04 to node02? [y/N]
```

With `--restart` the question says that the container is stopped and started again. Without a terminal, or with `-o json`/`-o yaml`, the command refuses unless `--yes` is given. Nothing is sent in that case.

## Checks before migrating

The command refuses, without sending the migration request, when:

- the guest is already on the target node: `qemu 230 is already on node node02`
- the target is not a cluster node: `target node "node9" is not part of the cluster`
- a VM is running and `--online` is missing: `VM 230 is running: add --online for a live migration, or shut it down first`
- a container is running and `--restart` is missing: `container 100 is running: add --restart (it is stopped, moved and started again), or shut it down first`

## Examples

### Stopped VM, wait for the result

```bash
pvecli vm migrate 230 --target node02 --wait
```

```
Migrating qemu/230 from node04 to node02 (online=false) ...
Task started: UPID:node04:...:qmigrate:230:root@pam:
Waiting for migration to complete...
Migration completed successfully
```

### Running VM, live

```bash
pvecli vm migrate 230 --target node02 --online --with-conntrack-state --wait
```

### Running container

```bash
pvecli vm migrate 100 --target node03 --restart --wait
```

### Automation

```bash
pvecli -o json vm migrate 230 --target node02 --online --wait --yes
```

Without `--wait`, the command returns when the task is queued and prints `Hint: use --wait to wait for completion`. Follow the task with `pvecli task wait <upid>`.

A failed task is an error (exit status 1) and includes the reason from the task log, for example `migration failed: ...`.

## Notes

- Proxmox VE checks live migration with local disks and the other storage requirements. pvecli reports its answer.
- Migration time depends on guest size, network and storage.

## API Endpoints

- `POST /nodes/{node}/qemu/{vmid}/migrate`, `POST /nodes/{node}/lxc/{vmid}/migrate`
- `GET /nodes/{node}/qemu/{vmid}/migrate`: preconditions
- `GET /nodes/{node}/tasks/{upid}/status`

## Required Permissions

- `VM.Migrate` on the guest

## See Also

- [ha](ha) - `ha migrate` for HA-managed guests
- [task](task) - follow tasks
- [info](info), [status](status)
