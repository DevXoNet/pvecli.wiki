# replication

Guest storage replication jobs. Proxmox VE 9.3 can skip the guest filesystem freeze during replication.

## Usage

```bash
pvecli replication list
pvecli replication create <guest>-<job> --target <node> [flags]
pvecli replication update <id> [flags]
pvecli replication delete <id>
```

The job id is `<guest>-<job>`, for example `230-0`.

## Examples

```bash
pvecli replication list

pvecli replication create 230-0 \
  --target node02 \
  --schedule "*/15" \
  --skip-freeze-fs \
  --rate 100

pvecli replication update 230-0 --disable
pvecli replication delete 230-0
```

`--skip-freeze-fs` does not call the guest agent freeze and thaw around the replication. Use it when freezing the guest filesystem is not acceptable. The replicated data is then crash-consistent rather than filesystem-consistent.

| Flag | Description |
|------|-------------|
| `--target` | Target node. Required for `create` |
| `--schedule` | Replication schedule, a subset of systemd calendar events |
| `--rate` | Rate limit in MB/s |
| `--comment` | Description |
| `--skip-freeze-fs` | Skip guest filesystem freeze and thaw |
| `--disable` | Disable the job |

`delete` marks the job for removal. It does not wait for the cleanup task.

## Confirmation

`create` does not ask. `update` and `delete` ask first:

- `Change replication job 230-0 (disable)?`
- `Remove replication job 230-0 (its replicated volumes are deleted on the target)?`

Without a terminal, or with `-o json`/`-o yaml`, they refuse unless `--yes` (`-y`) is given.

## API endpoints

```text
GET    /api2/json/cluster/replication
POST   /api2/json/cluster/replication
PUT    /api2/json/cluster/replication/{id}
DELETE /api2/json/cluster/replication/{id}
```

## Required permissions

- `create`/`update`/`delete`: `VM.Replicate` on the guest

## See also

- [vm migrate](migrate) - Move a guest to another node
- [snapshot](snapshot) - Local snapshots
