# ceph

Inspect Ceph health and resources, set Ceph flags and run rolling restarts through the Proxmox VE REST API. No SSH is needed. `health`, `status`, `osd`, `pools`, `flags` and `releases` only read; `flag` and `restart` change the cluster and ask for confirmation.

## Usage

```bash
pvecli ceph health
pvecli ceph status
pvecli ceph osd
pvecli ceph pools
pvecli ceph flags
pvecli ceph flag noautoscale set
pvecli ceph releases
pvecli ceph restart --service osd --plan
pvecli ceph restart --service osd --dry-run
```

By default, `pvecli` tries online Proxmox nodes until it finds one with an available Ceph API. Select a node explicitly when needed:

```bash
pvecli ceph status --node node1
```

## Human and automation output

Ceph commands display compact human-readable tables by default:

```bash
pvecli ceph health
```

```text
CEPH HEALTH - node2

+-------------+--------+-------+
|   STATUS    | CHECKS | MUTES |
+-------------+--------+-------+
| ✓ HEALTH_OK |      0 |     0 |
+-------------+--------+-------+
```

Use the global output flag for automation:

```bash
pvecli ceph health -o json
pvecli ceph status --output json
pvecli ceph osd -o yaml
```

## Commands

### `ceph health`

Shows the Ceph health state, active health checks, and muted warnings.

```bash
pvecli ceph health
```

Typical states are `HEALTH_OK`, `HEALTH_WARN`, and `HEALTH_ERR`.

### `ceph status`

Shows a concise cluster summary:

- health state;
- MON quorum and member names;
- OSD `up`, `in`, and total counts;
- placement group count and state;
- total and used capacity.

```bash
pvecli ceph status
```

For the complete Proxmox API response, request JSON or YAML:

```bash
pvecli ceph status -o json
```

### `ceph osd`

Shows the OSD topology and operational state:

- OSD name and host;
- `up`/`down` state;
- `in`/`out` state;
- device class;
- used and total space;
- assigned PG count;
- Ceph version.

```bash
pvecli ceph osd
```

An OSD can be `down` and `out` while the overall cluster remains `HEALTH_OK` when all placement groups are clean and sufficiently replicated.

### `ceph pools`

Lists Ceph pools with:

- pool type;
- replication `size` and `min_size`;
- placement group count;
- autoscaler mode;
- used capacity and usage percentage.

```bash
pvecli ceph pools
```

### `ceph flags` and `ceph flag`

Proxmox VE 9.3 exposes the Ceph global flags, including `noautoscale`. Set that flag before a Tentacle-to-Umbrella upgrade so the PG autoscaler does not split pools while mixed versions are running.

```bash
pvecli ceph flags
pvecli ceph flag noautoscale set
pvecli ceph flag noautoscale unset
```

`flag` accepts `set` or `unset` and calls `PUT /cluster/ceph/flags/{flag}`. A flag acts on the
whole Ceph cluster, so the command asks first (`Set the cluster-wide Ceph flag noautoscale?`).
Without a terminal, or with `-o json`/`-o yaml`, it refuses unless `--yes` is given.

### `ceph releases`

Lists the Ceph releases that can be installed on a node, including Umbrella when the cluster offers it.

```bash
pvecli ceph releases
pvecli ceph releases --node node1
```

### `ceph restart`

Rolling restart of Ceph daemons, one at a time, run by Proxmox VE as a task.

- Without `--node`: all daemons of `--service` (`mon`, `mgr`, `mds` or `osd`) in the cluster
  (`POST /cluster/ceph/restart-bulk`).
- With `--node`: only the OSDs of that node (`POST /nodes/{node}/ceph/restart-bulk`). `--service`
  other than `osd` is refused together with `--node`. `--resume` continues an interrupted per-node run.

| Flag | Description |
|------|-------------|
| `--service` | Daemon type for a cluster-wide restart |
| `--node` | Restart the OSDs of this node |
| `--only-outdated` | Restart only OSDs running an older binary than the installed one |
| `--resume` | Resume an interrupted per-node OSD restart (needs `--node`) |
| `--plan` | Local, approximate preview; sends no request that changes anything |
| `--dry-run` | Ask Proxmox VE for its plan; restarts nothing |
| `--timeout` | Seconds to wait for the restart task or the `--dry-run` task (default 3600) |
| `--no-wait` | Return the task id as soon as the restart is queued, without checking its result |
| `-y`, `--yes` | Do not ask for confirmation |

#### Looking before restarting: `--plan` vs `--dry-run`

| | `--plan` | `--dry-run` |
|---|---|---|
| Who decides | pvecli, locally | Proxmox VE |
| Requests | `GET /cluster/ceph/metadata` only | the same `POST ... restart-bulk` with `dry-run=1`; needs `Sys.Modify` |
| Result | list of daemons the restart would cover | task log with the server's restart plan; pvecli waits for the task and prints the log |
| Health / ok-to-stop checks | no | run by the server |
| `--only-outdated` | approximated | decided by the server |

Neither is a guarantee: the cluster can change before the real run, and Proxmox VE can still refuse
or stop during the restart. `--plan` cannot be combined with `--dry-run` or `--resume`. A failed
dry-run task is an error (`dry-run task did not finish OK: ...`).

```bash
pvecli ceph restart --node node1 --plan
pvecli ceph restart --node node1 --dry-run
pvecli ceph restart --node node1 --only-outdated
pvecli ceph restart --node node1 --resume
pvecli ceph restart --service mon --plan
pvecli ceph restart --service mon --dry-run --timeout 600
```

`--plan` output:

```text
Restart of osd (node node1), approximate:
  osd.0        on node1        19.2.3
  osd.1        on node1        19.2.2 (older than the version installed on its node)

Approximate local preview from GET /cluster/ceph/metadata. Proxmox VE decides the order and runs its health and ok-to-stop checks only during the restart (or --dry-run); it can refuse or stop. This does not mean the restart will succeed or is safe.
```

#### Confirmation

A real restart (without `--plan` or `--dry-run`) asks first:

```
[env prod @ pve1.example.com] Restart all Ceph OSDs on node node1, one at a time? [y/N]
[env prod @ pve1.example.com] Restart all Ceph mon daemons in the cluster, one at a time? [y/N]
```

Without a terminal, or with `-o json`/`-o yaml`, it refuses unless `--yes` is given.

#### Waiting for the restart

A real restart waits for the Proxmox VE task (`--timeout`, default one hour) and fails with exit 1
when the task fails (`ceph restart: task failed with status: ...`). A task that ends with
`WARNINGS: n` counts as success; the warnings go to stderr. The result has `task_id` and `node`.
If the wait times out, the restart keeps running on the server: follow it with
`pvecli task wait <upid>`. `--no-wait` returns the task id at once without checking the result.

#### Leftover `noout`

During an OSD restart Proxmox VE sets the `noout` flag on each OSD it restarts and unsets it at the
end. In Proxmox VE 9.3.1 the flag can stay set: when the restart task is stopped, and after
`--resume`. While `noout` is set, Ceph does not mark a failed OSD out, so it does not start recovery,
and Proxmox VE refuses the next ordinary OSD restart (the `OSD_FLAGS` health check blocks it).

After an OSD restart has ended (`--node`, or `--service osd`; OK or failed), pvecli reads
`GET /cluster/ceph/status` and warns on stderr about OSDs that still have `noout` (only the OSDs of
`--node`, read from `GET /cluster/ceph/metadata`). The JSON result then has `noout_left`. The exit
status does not change. There is no check after `--no-wait`, `--dry-run` or a wait that timed out,
because the task may still be running.

```text
Warning: osd.4 still has the 'noout' flag after the restart. Proxmox VE does not always unset it (after a stopped or resumed restart). While it is set, Ceph does not mark the OSD out when it fails, and Proxmox VE refuses the next OSD restart (the OSD_FLAGS health check blocks it). Unless it was set on purpose, unset it with: ceph osd rm-noout osd.4
```

A leftover flag and one you set on purpose look the same, so pvecli only warns and changes nothing.

#### OSDs left down

A failed OSD restart task can leave an OSD down. One cause seen in Proxmox VE 9.3.1:
`ceph-osd@.service` allows 3 starts in 30 minutes, so systemd refuses a further restart within
that time (`start-limit-hit`) and the OSD stays stopped. After a failed OSD restart task, pvecli
reads the OSD tree (`GET /nodes/{node}/ceph/osd`, from the node that ran the task) and warns on
stderr about every OSD in scope that is not up, with its node and the commands to start it:

```text
Warning: osd.4 is down after the failed restart. Check 'journalctl -u ceph-osd@4' on node node5; if systemd refused to start it ('start-limit-hit'), start it there with: systemctl reset-failed ceph-osd@4 && systemctl start ceph-osd@4
```

The command still fails with the task's error (exit 1). There is no such check after a successful
task: Proxmox VE waits for every restarted OSD to come back up. Avoid restarting the same OSD more
than twice within 30 minutes.

#### Errors

| Message | Meaning |
|---------|---------|
| `--service is required for a cluster-wide restart (or use --node <node> for its OSDs)` | Give `--service` or `--node` |
| `--node restarts the OSDs of one node only; --service mon restarts it cluster-wide, so drop --node` | `--node` with mon/mgr/mds |
| `--resume applies to a per-node OSD restart; add --node` | `--resume` without `--node` |
| `--plan is a local preview; it cannot be combined with --dry-run or --resume` | |

The guided Ceph service-key rotation helper has no separate API endpoint. Rotate keys on the node with the Ceph tools.

## Flags

| Flag | Description |
|------|-------------|
| `--node <name>` | Query a specific Proxmox node instead of auto-detection (for `restart`: the node whose OSDs restart) |
| `--output, -o <format>` | Select `text`, `json`, or `yaml` output |
| `--env, -e <name>` | Select a configured Proxmox environment |
| `--debug, -d` | Enable debug request output |

## API endpoints

```text
GET /api2/json/nodes/{node}/ceph/status
GET /api2/json/nodes/{node}/ceph/osd
GET /api2/json/nodes/{node}/ceph/pool
GET /api2/json/cluster/ceph/flags
PUT /api2/json/cluster/ceph/flags/{flag}
POST /api2/json/cluster/ceph/restart-bulk
POST /api2/json/nodes/{node}/ceph/restart-bulk
GET /api2/json/nodes/{node}/ceph/releases
GET /api2/json/cluster/ceph/metadata
GET /api2/json/nodes/{node}/tasks/{upid}/status
GET /api2/json/nodes/{node}/tasks/{upid}/log
GET /api2/json/cluster/ceph/status
GET /api2/json/nodes/{node}/ceph/osd
```

## Required permissions

- Read commands: `Sys.Audit` or `Datastore.Audit` on `/`.
- `ceph flag`, `ceph restart` (including `--dry-run`): `Sys.Modify` on `/`.
- `ceph restart --plan`, and the checks after an OSD restart (leftover `noout`, OSDs left down):
  `Sys.Audit` or `Datastore.Audit` on `/` (`GET /cluster/ceph/metadata`, `GET /cluster/ceph/status`,
  `GET /nodes/{node}/ceph/osd`). Without it the checks only print a warning.

## Troubleshooting

### Ceph API unavailable

```text
Ceph API unavailable on checked nodes
```

Verify that:

1. Ceph is configured on the cluster;
2. at least one Proxmox node is online and reachable;
3. the API token has audit permissions;
4. the selected `--node` participates in or can query the Ceph cluster.

### JSON shown instead of tables

Check the configured and command-specific output formats:

```bash
pvecli config get output_format
pvecli config set output_format text
pvecli ceph health -o text
```

## See also

- [cluster](cluster) - Cluster, node, resource, and mounted storage overview
- [config](config) - API environments and output configuration
