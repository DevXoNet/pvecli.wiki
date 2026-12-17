# snapshot

Create and manage snapshots of VMs and containers.

## Usage

```bash
# Create snapshot
pvecli snapshot <vmid> [--name <name>] [--description <desc>] [--no-ram]

# Delete snapshot
pvecli snapshot del <vmid> --name <name>

# Roll back
pvecli snapshot rollback <vmid> --name <name>
```

## Description

The snapshot command creates instant snapshots of VMs and containers. Snapshots capture the current state and can be used to quickly restore to a previous point in time.

**Note:** This is different from backups. Snapshots are stored on the same storage as the VM/container and are meant for quick rollbacks, not long-term backup storage.

## Features

- Creates instant snapshots of VMs and containers
- Includes RAM state by default for QEMU VMs (live snapshots)
- Automatic snapshot name generation if not specified
- Checks for duplicate snapshot names before creation
- Delete snapshots by name
- Supports both VMs (QEMU) and containers (LXC)
- Waits until the snapshot task finishes. `--timeout` is 300 seconds
- Respects configured output format (JSON, YAML, or Text)

## Flags

### Create Snapshot

- `--name` - Snapshot name (auto-generated with timestamp if not specified)
- `--description` - Snapshot description (optional)
- `--no-ram` - Exclude RAM/VM state from snapshot (RAM included by default for QEMU VMs)
- `--timeout` - Seconds to wait for the task (default: 300)

### Rollback

- `--name` - Snapshot name (required)
- `--timeout` - Seconds to wait for the task (default: 300)
- `--sync-time-on-resume` - For a QEMU VM, override guest clock sync after a rollback that includes RAM

```bash
pvecli snapshot rollback 230 --name before-upgrade
pvecli snapshot rollback 230 --name before-upgrade --sync-time-on-resume
```

### Delete Snapshot

- `--name` - Snapshot name to delete (required)
- `--timeout` - Seconds to wait for the task (default: 300)

## Examples

### Create snapshot with auto-generated name

```bash
pvecli snapshot 100
```

Output (JSON format):
```json
{
  "description": "",
  "node": "node01",
  "snapshot": "snap_1699876800",
  "status": "success",
  "message": "Snapshot 'snap_1699876800' created successfully",
  "task_id": "UPID:node01:0021725B:029669CF:6915DA60:qmsnapshot:100:root@pam!pvecli:",
  "type": "vm",
  "vmid": "100"
}
```

### Create snapshot with custom name and description

```bash
pvecli snapshot 100 --name my-snapshot --description "Before upgrade"
```

Output (JSON format):
```json
{
  "description": "Before upgrade",
  "node": "node01",
  "snapshot": "my-snapshot",
  "status": "success",
  "message": "Snapshot 'my-snapshot' created successfully",
  "task_id": "UPID:node01:0021725B:029669CF:6915DA60:qmsnapshot:100:root@pam!pvecli:",
  "type": "vm",
  "vmid": "100"
}
```

The command returns after the task succeeds. Text output is the message only.

### Create snapshot without RAM (disk only)

```bash
pvecli snapshot 100 --name disk-only --no-ram
```

This creates a snapshot of the disk only, without including the VM's RAM state. Useful for:
- Smaller snapshot size
- Snapshots of stopped VMs
- LXC containers (which don't support RAM snapshots)

### Delete snapshot

```bash
pvecli snapshot del 100 --name my-snapshot
```

Output (JSON format):
```json
{
  "node": "node01",
  "snapshot": "my-snapshot",
  "status": "success",
  "message": "Snapshot 'my-snapshot' deleted successfully",
  "task_id": "UPID:node01:0021725C:029669D0:6915DA61:qmdelsnapshot:100:root@pam!pvecli:",
  "type": "vm",
  "vmid": "100"
}
```

## How It Works

### 1. Instance Location

The command automatically locates which node the VM/container is running on by querying the Proxmox API.

### 2. Duplicate Name Check

Before creating a snapshot, the command checks if a snapshot with the same name already exists. If it does, an error is returned:

```json
{
  "error": "snapshot name 'my-snapshot' already exists",
  "status": "failed",
  "vmid": "100"
}
```

### 3. Snapshot Creation

The snapshot is created using the Proxmox snapshot API:

- **QEMU VMs**: `POST /nodes/{node}/qemu/{vmid}/snapshot`
- **LXC Containers**: `POST /nodes/{node}/lxc/{vmid}/snapshot`

### 4. RAM State (QEMU VMs only)

By default, QEMU VM snapshots include the RAM state (`vmstate=1`). This creates a "live snapshot" that captures:
- Disk state
- RAM contents
- Running processes

When restored, the VM continues from the exact point where the snapshot was taken.

**LXC containers** do not support RAM snapshots - they only snapshot the filesystem.

### 5. Auto-Generated Names

If no `--name` is provided, a snapshot name is automatically generated using the current Unix timestamp:

```
snap_1699876800
```

## Error Handling

### Duplicate snapshot name

```bash
pvecli snapshot 100 --name my-snapshot
# Run again with same name
pvecli snapshot 100 --name my-snapshot
```

Output:
```json
{
  "error": "snapshot name 'my-snapshot' already exists",
  "status": "failed",
  "vmid": "100"
}
```

### Delete without name

```bash
pvecli snapshot del 100
```

Output:
```json
{
  "error": "--name flag is required",
  "status": "failed",
  "vmid": "100"
}
```

### Snapshot not found

```bash
pvecli snapshot del 100 --name nonexistent
```

Output:
```json
{
  "error": "snapshot 'nonexistent' not found",
  "status": "failed",
  "vmid": "100"
}
```

## Output Formats

The command respects the configured output format setting.

### JSON Format (`--output json` or `-o json`)

```json
{
  "description": "Before upgrade",
  "node": "node01",
  "snapshot": "my-snapshot",
  "status": "success",
  "message": "Snapshot 'my-snapshot' created successfully",
  "task_id": "UPID:node01:0021725B:029669CF:6915DA60:qmsnapshot:100:root@pam!pvecli:",
  "type": "vm",
  "vmid": "100"
}
```

### YAML Format

```yaml
description: Before upgrade
node: node01
snapshot: my-snapshot
status: success
message: Snapshot 'my-snapshot' created successfully
task_id: 'UPID:node01:0021725B:029669CF:6915DA60:qmsnapshot:100:root@pam!pvecli:'
type: vm
vmid: "100"
```

### Text Format

```
Snapshot 'my-snapshot' created successfully
```

Text mode prints that line after the task has finished. JSON and YAML also include the task id.

## Monitoring Snapshot Progress

Create, delete, and rollback wait for the task. On failure the command exits with the task error. The task id in JSON is the completed task:

Or check in the Proxmox web interface:

```
Datacenter > Tasks
```

## Technical Details

### API Endpoints

**Create Snapshot:**
```
POST /api2/json/nodes/{node}/qemu/{vmid}/snapshot
POST /api2/json/nodes/{node}/lxc/{vmid}/snapshot
```

**Delete Snapshot:**
```
DELETE /api2/json/nodes/{node}/qemu/{vmid}/snapshot/{snapname}
DELETE /api2/json/nodes/{node}/lxc/{vmid}/snapshot/{snapname}
```

**Rollback:**
```
POST /api2/json/nodes/{node}/qemu/{vmid}/snapshot/{snapname}/rollback
POST /api2/json/nodes/{node}/lxc/{vmid}/snapshot/{snapname}/rollback
```

**List Snapshots:**
```
GET /api2/json/nodes/{node}/qemu/{vmid}/snapshot
GET /api2/json/nodes/{node}/lxc/{vmid}/snapshot
```

### Parameters

- `snapname` - Snapshot name
- `description` - Optional description
- `vmstate` - Include RAM state (1 or 0, QEMU VMs only)

### Snapshot Types

1. **Live Snapshot (QEMU VMs with RAM)**
   - Includes disk + RAM state
   - VM can be restored to exact running state
   - Larger snapshot size
   - Default behavior

2. **Disk Snapshot (--no-ram or LXC)**
   - Includes disk state only
   - VM must be restarted after restore
   - Smaller snapshot size
   - Only option for LXC containers

## Best Practices

1. **Use descriptive names** - Name snapshots clearly (e.g., "before-kernel-upgrade")
2. **Add descriptions** - Document why the snapshot was created
3. **Clean up old snapshots** - Delete snapshots after they're no longer needed
4. **Don't rely on snapshots for backups** - Use proper backups for long-term storage
5. **Monitor snapshot tasks** - Check task completion before making changes
6. **Limit snapshot count** - Too many snapshots can impact performance
7. **Use --no-ram for disk-only** - When RAM state is not needed

## Limitations

- Snapshots are stored on the same storage as the VM/container
- Not suitable for long-term backup storage
- LXC containers do not support RAM snapshots
- Snapshot names must be unique per VM/container
- Does not wait for snapshot completion (returns immediately with task ID)
- Cannot snapshot running VMs with certain configurations (e.g., raw disks)

## Snapshots vs Backups

| Feature | Snapshots | Backups |
|---------|-----------|----------|
| Storage | Same as VM | Separate storage (PBS/NFS) |
| Speed | Very fast | Slower |
| Use case | Quick rollback | Long-term storage |
| Impact on source | Uses source storage | Independent |
| Recommended for | Testing, upgrades | Disaster recovery |

## Related Commands

- `pvecli list` - List all VMs and containers
- `pvecli status <vmid>` - Check VM/CT status
- `pvecli task <task_id>` - Monitor task progress

## See Also

- [Proxmox VE Snapshots Documentation](https://pve.proxmox.com/wiki/Snapshots)
- [Proxmox VE Backup and Restore](https://pve.proxmox.com/wiki/Backup_and_Restore)
