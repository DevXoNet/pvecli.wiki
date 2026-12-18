# vm destroy

Destroy a **stopped** VM with everything that belongs to it.

## Usage

```bash
pvecli vm destroy <vmid> [--timeout 600] [--no-wait] [-y]
```

| Flag | Description |
|------|-------------|
| `--timeout` | Seconds to wait for the destroy task (default 600) |
| `--no-wait` | Return as soon as the task is queued, without checking its result |
| `-y`, `--yes` | Do not ask for confirmation |

## What is removed

The command sends `DELETE /nodes/{node}/qemu/{vmid}` with `purge=1` and `destroy-unreferenced-disks=1`:

- every disk in the VM configuration, including EFI/TPM state and the cloud-init drive
- disks with the VMID on enabled storages that the configuration no longer references
- the VMID in backup jobs, replication jobs and HA
- VM-specific permissions and firewall rules

**Backup archives are kept.** Delete them separately with `pvecli backup delete` if you want
them gone.

## Only a stopped VM

It reads the VM state first and refuses, without sending anything, when:

| Case | Message |
|------|---------|
| The VM is running or paused | `VM 120 is running: only a stopped VM is destroyed; shut it down first (pvecli shutdown 120)` |
| HA is set to start it: the **requested** HA state (`ha-manager config`) is `started` or not set | `VM 120 is managed by HA with requested state "started", so HA may start it at any moment: set its HA state to stopped first (ha-manager set vm:120 --state stopped)` |
| The HA manager is starting or moving it | `VM 120 is managed by HA with state "request_start", ...` |
| The ID is a container | `120 is a container, not a VM; 'vm destroy' only destroys VMs` |
| The state cannot be read | `cannot read the state of VM 120, so it is not destroyed: ...` |

The CLI never stops a VM itself. If the VM is started between the check and the request, Proxmox VE
refuses the destroy (`VM 120 is running - destroy failed`, verified on 9.3.1); it also refuses a VM
with `protection: 1`. Reading the requested HA state needs `Sys.Audit` on `/`.

## Confirmation

```
[env prod @ pve1.example.com] Destroy VM 120 (web-old) on node02 with all its disks (also unreferenced disks with its VMID) and its backup, replication and HA entries? This cannot be undone; backup archives are kept [y/N]
```

Without a terminal, or with `-o json`/`-o yaml`, it refuses unless `--yes` is given.

## Examples

```bash
pvecli shutdown 120
pvecli vm destroy 120
pvecli -o json vm destroy 120 --yes
```

JSON output:

```json
{
  "message": "VM 120 destroyed",
  "node": "node02",
  "status": "success",
  "task_id": "UPID:node02:...:qmdestroy:120:root@pam:",
  "vmid": "120"
}
```

## Permissions

`VM.Allocate` on `/vms/<vmid>`.
