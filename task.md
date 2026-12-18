# task

Follow Proxmox VE tasks (backup, migration, start, clone, ...). Commands that start a task wait for it
by default and print its UPID with `--no-wait` or in JSON as `task_id`. Use these commands to
follow it later.

## Usage

```bash
pvecli task list [--limit <n>] [--node <node>]
pvecli task status <upid>
pvecli task log <upid> [--lines <n>]
pvecli task wait <upid>
```

Always put the UPID in single quotes: it contains `!` (for API tokens), which the shell would expand.

## task list

| Flag | Description |
|------|-------------|
| `--limit` | Maximum number of tasks (default 50) |
| `--node` | Only this node |

Without `--node`, the tasks of all nodes are merged, newest first. When a node does not answer, the
tasks of the other nodes are still printed, stderr names the missing node
(`Warning: the task list is incomplete: N node(s) could not be read`) and the exit status is **1**.

Text output is a table with local start times:

```
START                NODE    TYPE      ID   USER                STATUS   UPID
2026-11-06 14:45:00  node04  qmreboot  230  root@pam!pvecli     OK       UPID:node04:...:
```

`STATUS` is `running` while the task has no end time, otherwise its exit status. JSON (`-o json`) has
the raw Proxmox VE fields: `upid`, `node`, `type`, `id`, `user`, `starttime`, `endtime`, `status`.

## task status

```bash
pvecli -o json task status 'UPID:node04:001B2849:0211CDCC:690CB7B8:qmreboot:230:root@pam!pvecli:'
```

```json
{
  "exitstatus": "OK",
  "id": "230",
  "node": "node04",
  "starttime": 1762441144,
  "status": "stopped",
  "type": "qmreboot",
  "upid": "UPID:node04:...",
  "user": "root@pam"
}
```

`status` is `running` or `stopped`. When stopped, `exitstatus` is `OK`, `WARNINGS: n` or an error
text.

## task log

| Flag | Description |
|------|-------------|
| `--lines` | Number of lines (default 50; `0` = all) |

The output contains `upid` and `log` (a list of lines).

## task wait

Polls the task every 2 seconds until it stops. On success it prints `Task completed successfully`
(exit status 0). A task that ends with `WARNINGS: n` did its work: it prints
`Task completed with warnings` (exit status 0, JSON field `warnings`) and the `WARN:` lines of the task
log on stderr. The same applies to every command that waits for a task. If the task fails, it prints the task status and the error
`task failed with exit status: <status>` (exit status 1).

`--timeout <seconds>` limits the wait: after that time it fails with
`task is still running after N seconds (it was not stopped); wait again with: pvecli task wait <upid>`
(exit status 1). The task itself keeps running on the node. Without `--timeout` (or with `0`) it
waits until the task ends.

```bash
pvecli task wait "$UPID" --timeout 1800
```

## UPID format

```
UPID:<node>:<pid>:<pstart>:<starttime>:<type>:<id>:<user>:
```

The node is taken from the UPID; an invalid value gives `invalid UPID format`.

## Example: start a backup and follow it

```bash
UPID=$(pvecli -o json backup create --vmid 230 --storage PBS_HomeLAB --no-wait | jq -r .task_id)
pvecli task status "$UPID"
pvecli task log "$UPID" --lines 0
pvecli task wait "$UPID"
```

## API Endpoints

- `GET /nodes`, `GET /nodes/{node}/tasks`
- `GET /nodes/{node}/tasks/{upid}/status`
- `GET /nodes/{node}/tasks/{upid}/log`

## Required Permissions

- `Sys.Audit` on the node for tasks of other users; your own tasks are always visible

## See Also

- [backup](backup), [migrate](migrate), [clone](clone)
