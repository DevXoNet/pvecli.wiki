# backup

List, create and delete guest backups (vzdump archives on PBS, NFS, CIFS, a directory storage, ...).

## Usage

```bash
pvecli backup list --storage <name|pbs|nfs> [--vmid <id>] [--node <node>]
pvecli backup create (--vmid <id[,id...]> | --all) [flags]
pvecli backup delete <volid> --storage <name|pbs|nfs> [--node <node>] [-y]
```

`--storage` takes a storage name, or the type `pbs`/`nfs`; a type selects the first enabled storage
of that type.

## backup list

| Flag | Description |
|------|-------------|
| `-s`, `--storage` | Storage name or type (required) |
| `-v`, `--vmid` | Only backups of this guest |
| `--node` | Node to read from. Required for node-local storage such as `local` |

Only backup archives are listed (`content=backup`); disks, ISO images and templates are left out.

```bash
pvecli backup list -s pbs
pvecli -o json backup list --storage PBS_HomeLAB --vmid 230
pvecli backup list --storage local --node node01
```

Each entry is the Proxmox VE storage content item, for example:

```json
{
  "content": "backup",
  "ctime": 1730905500,
  "format": "pbs-vm",
  "notes": "k8s-master",
  "size": 5368709120,
  "vmid": 230,
  "volid": "PBS_HomeLAB:backup/vm/230/2025-11-06T14:45:00Z"
}
```

A volume ID has the form `<storage>:<path>`. On PBS it is `<storage>:backup/{vm|ct}/<vmid>/<time>`; on a
file storage it is `<storage>:backup/vzdump-qemu-<vmid>-<time>.vma.zst` and similar.

## backup create

Start a vzdump backup on one node and wait for it.

| Flag | Description |
|------|-------------|
| `--vmid` | Guest ID, or a comma-separated list |
| `--all` | Back up every guest on the node |
| `--storage` | Target storage. Without it the node's vzdump default is used (usually `local`), and a note says so |
| `--mode` | `snapshot` (default), `suspend` or `stop` |
| `--notification-mode` | `auto`, `legacy-sendmail`, `notification-system` or `none` (`none` suppresses mail for this run; PVE 9.3) |
| `--node` | Node that runs the backup |
| `--timeout` | Seconds to wait for the task (default 21600 = 6 h) |
| `--no-wait` | Return once the task is queued |
| `-y`, `--yes` | Do not ask for confirmation |

Which node runs the backup: `--node`, or the node of the guest when one `--vmid` is given, or the only
node of a single-node cluster. With a list or `--all` in a cluster of several nodes, `--node` is
required. vzdump backs up only the guests on that node.

`--mode stop` and `--mode suspend` interrupt running guests, so they ask first
(`Back up guest 230 on node04 in stop mode (running guests are interrupted)?`). Snapshot mode does
not ask. Without a terminal, or with `-o json`/`-o yaml`, the question is refused unless `--yes` is
given.

```bash
pvecli backup create --vmid 230 --storage PBS_HomeLAB
pvecli backup create --vmid 230 --storage PBS_HomeLAB --notification-mode none
pvecli backup create --all --storage PBS_HomeLAB --node node01 --mode stop --yes
pvecli backup create --vmid 230 --storage PBS_HomeLAB --no-wait
```

Output: `Backup completed`; with `--no-wait`:
`Backup task started; follow it with: pvecli task wait <upid>`. JSON contains `node` and `task_id`.
A failed task is an error (`backup: ...`), exit status 1.

## backup delete

Deletes one backup archive. The volume must appear in the backup list of that storage. A disk image or
any other content type is refused and left in place. It asks first:
`Permanently delete backup <volid>?`.

| Flag | Description |
|------|-------------|
| `-s`, `--storage` | Storage name or type (required) |
| `--node` | Node that holds the backup. Required for node-local storage |
| `-y`, `--yes` | Do not ask for confirmation |

```bash
pvecli backup delete 'PBS_HomeLAB:backup/vm/230/2025-11-05T14:45:00Z' -s PBS_HomeLAB
```

Output: `Backup <volid> deleted successfully`.

## Errors

| Message | Meaning |
|---------|---------|
| `storage local is local to each node; pass --node` | Node-local storage needs `--node` |
| `storage X is disabled or not active on node N` | Enable it, or use another node |
| `no enabled pbs storage for backups found` | No storage of that type |
| `--vmid or --all is required` | `backup create` needs a target |
| `not confirmed: ...` | No terminal and no `--yes` |

## Automation: keep the newest three backups

Review the list before deleting anything. `--yes` is needed without a terminal:

```bash
pvecli -o json backup list -s PBS_HomeLAB --vmid 230 \
  | jq -r 'sort_by(.ctime) | reverse | .[3:] | .[].volid' \
  | while read -r volid; do
      pvecli backup delete "$volid" -s PBS_HomeLAB --yes
    done
```

Proxmox VE can do this itself with prune settings on the storage or the backup job; prefer that.

## API Endpoints

- `GET /nodes/{node}/storage/{storage}/content?content=backup`
- `DELETE /nodes/{node}/storage/{storage}/content/{volid}`
- `POST /nodes/{node}/vzdump`, `GET /nodes/{node}/tasks/{upid}/status`

## Required Permissions

- List: `Datastore.Audit` or `Datastore.AllocateSpace` on the storage
- Create: `VM.Backup` on the guests and `Datastore.AllocateSpace` on the storage
- Delete: `Datastore.Allocate` on the storage, or `Datastore.AllocateSpace` on the storage together with `VM.Backup` on the guest

## See Also

- [snapshot](snapshot), [task](task), [storage](storage)
