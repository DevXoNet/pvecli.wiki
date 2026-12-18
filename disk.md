# vm disk resize

Grow a VM disk. Container volumes use [lxc resize](lxc).

## Usage

```bash
pvecli vm disk resize <vmid> --size <size> [--disk <disk>] [flags]
```

## Flags

| Flag | Description |
|------|-------------|
| `--disk` | Disk to resize, e.g. `scsi0`, `virtio0`, `sata0` (default `scsi0`) |
| `--size` | New size: `+10G` grows by 10 GiB, `50G` sets the total size (required) |
| `--timeout` | Seconds to wait for the resize task (default 300) |
| `-y`, `--yes` | Do not ask for confirmation |

## Confirmation

A disk cannot be shrunk again, so the command asks first:

```
[env prod @ pve1.example.com] Resize disk scsi0 of VM 230 on node04 to +10G (a disk cannot be shrunk again)? [y/N]
```

Without a terminal, or with `-o json`/`-o yaml`, it refuses unless `--yes` is given.

## Examples

```bash
pvecli vm disk resize 230 --size +10G                 # scsi0, grow by 10 GiB
pvecli vm disk resize 230 --disk virtio0 --size 100G  # set to 100 GiB
pvecli -o json vm disk resize 230 --disk scsi1 --size +20G --yes
```

Text output:

```
Disk scsi0 on VM 230 resized to +10G
```

JSON output:

```json
{
  "action": "resize",
  "disk": "scsi0",
  "message": "Disk scsi0 on VM 230 resized to +10G",
  "node": "node04",
  "size": "+10G",
  "status": "success",
  "task_id": "UPID:node04:..."
}
```

The command waits for the Proxmox task. A failed resize is an error with the reason from the task log.

## Size format

A number with an optional unit `K`, `M`, `G` or `T` (powers of 1024), as Proxmox VE accepts it:
`+512M`, `+10G`, `50G`, `1T`. A leading `+` adds to the current size. Without it, the value is the
new total size, which must be larger than the current one.

## After resizing

The guest OS sees a larger disk but its partitions and file systems are unchanged. Inside a Linux guest, for example:

```bash
growpart /dev/sda 1        # grow partition 1
resize2fs /dev/sda1        # ext4
xfs_growfs /               # xfs
```

On Windows, use Disk Management → Extend Volume.

## Limitations

- Disks can only grow.
- VMs only; for containers use `lxc resize`.
- The storage must have enough free space.

## API Endpoints

- `PUT /nodes/{node}/qemu/{vmid}/resize`
- `GET /nodes/{node}/tasks/{upid}/status`

## Required Permissions

- `VM.Config.Disk` on the VM

## See Also

- [lxc](lxc) - `lxc resize`
- [info](info) - disk configuration
