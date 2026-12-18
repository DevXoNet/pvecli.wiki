Technical documentation for all `pvecli` commands. Run `pvecli <command> --help` for the exact flags
of the installed version.

## Commands

| Command | Description |
|---------|-------------|
| [access](access) | List API tokens of a user |
| [agent](agent) | QEMU guest agent: ping, network, OS and file-system info, exec, time |
| [backup](backup) | List, create and delete backups |
| [ceph](ceph) | Ceph health, OSDs, pools, flags, releases and rolling restarts |
| [cluster](cluster) | Cluster overview, datacenter options, next free guest ID |
| [cluster update](cluster-update) | Upgrade all nodes via SSH (apt), one at a time |
| [config](config) | Environments (`~/.devxo/pve.yaml`) and global settings |
| [console](console) | Console access (browser, terminal, VNC, SSH) |
| [guest](guest) | Guest identity, restore and configuration |
| [ha](ha) | HA rules, node maintenance and HA migration |
| [info](info) | Configuration of a VM or container |
| [list](list) | List VMs and containers |
| [lxc](lxc) | Create containers (unprivileged, SSH key), templates, conversion and resize |
| [node](node) | Journal, API access log, APT history, network and firewall |
| [notify](notify) | Notification matchers |
| [oci](oci) | OCI image operations (Proxmox VE 9.1+) |
| [pool](pool) | Resource pools and SDN VNet members |
| [reboot](reboot) | Reboot a VM or container |
| [replication](replication) | Storage replication jobs |
| [san](san) | Shared SAN, multipath and NVMe over Fabrics |
| [sdn](sdn) | SDN zones, VRFs, routes and fabrics |
| [shutdown](shutdown) | Clean shutdown of a VM or container |
| [snapshot](snapshot) | Create, list, delete and roll back snapshots |
| [start](start) | Start a VM or container |
| [status](status) | State of a VM or container |
| [stop](stop) | Hard-stop a VM or container |
| [storage](storage) | Datacenter storage, including NVMe-oF and LVM snapshot chains |
| [task](task) | List, follow and wait for tasks |
| [top](top) | Real-time monitoring |
| [vm clone](clone) | Create a VM from a template (full or linked) |
| [vm destroy](destroy) | Destroy a stopped VM with its disks and job entries |
| [vm disk resize](disk) | Grow a VM disk |
| [vm migrate](migrate) | Move a VM or container to another node |
| [vm suspend / resume](suspend-resume) | Pause and continue a VM |
| [vm template](template) | Convert a VM into a template |

The VM-only operations are subcommands of `vm`, for example `pvecli vm migrate 230 --target node02`.
There is no top-level `migrate`, `clone`, `destroy`, `template`, `suspend` or `resume` command.

## Requirements

- Proxmox VE 9.x cluster with API access. Commands for Proxmox VE 9.3 features (SAN, guest
  identity, HA rules, SDN fabrics, node logs) need 9.3.
- An API token with the permissions of the commands you use (see below).
- Go 1.26.12 or later to build from source.

## Configuration

```yaml
# ~/.devxo/pve.yaml
environments:
  prod:
    api_url: "https://pve-prod.example.com:8006/api2/json"
    token_id: "automation@pve!cli"
    token_secret: "<secret>"
    ca_cert: ~/.devxo/pve-root-ca.pem
  dev:
    api_url: "https://pve-dev.example.com:8006/api2/json"
    token_id: "automation@pve!dev"
    token_secret: "<secret>"
default_env: prod
```

```bash
pvecli -e prod list
pvecli -e dev start 100
```

Create it with `pvecli config`. All options, including SSH and the older single-cluster format,
are in [config](config).

## Output, errors and exit codes

- `--output`/`-o text|json|yaml` overrides `output_format` for one command.
- In `json`/`yaml` mode stdout carries only the result; progress messages go to stderr.
- Errors exit with status 1. In text mode they are printed to stderr as `Error: ...`; in
  `json`/`yaml` mode as `{"error": "..."}` on stdout.
- Commands that start a Proxmox task wait for it and report a failed task as an error with the
  reason from the task log. A task that ends with `WARNINGS: n` is a success; its `WARN:` lines are
  printed on stderr. Power actions (`start`, `stop`, `shutdown`, `reboot`, `vm suspend`,
  `vm resume`) take `--timeout` and `--no-wait`.
- `instance <id> is already running` / `is not running` go to stderr, exit status 1.
- `agent exec` exits with the guest command's exit status.
- `sdn fabrics status` prints partial data with a warning on stderr and exits with status 1.
- Commands that act on one node need `--node` in a cluster with more than one node.
- pvecli never retries a request that changes something.
- `--debug` prints API requests to stderr with secrets replaced by `<redacted>`.

## Confirmations

Commands that delete, interrupt or change existing infrastructure ask first. The question names the
environment, the API host, the target and the action:

```
[env prod @ pve1.example.com] Shut down qemu 100 on node1? [y/N]
```

`--yes`/`-y` skips the question. Without a terminal, or in `json`/`yaml` mode, these commands refuse
with `not confirmed: ...` unless `--yes` is given, and send nothing. They are:

- guests: stop, shutdown, reboot, vm destroy, vm suspend, vm migrate, vm disk resize, lxc resize,
  snapshot del/rollback, vm/lxc template, guest restore `--force`, guest config, agent exec
- backups: backup create with `--mode stop|suspend`, backup delete
- cluster and nodes: cluster update, cluster options set, node network set/reload,
  node firewall set, storage add/set
- HA: ha rules create/update/delete, ha migrate, ha maintenance
- Ceph: ceph flag, ceph restart (not with `--dry-run` or `--plan`)
- SAN: san multipath add/set/delete, `san multipath overrides --set`
- other: notify matchers update/delete, replication update/delete, sdn apply, `pool vnet --remove`

Commands that only add something, or stage a change that a confirmed command applies later, do not
ask: start, vm resume, vm clone, lxc create, snapshot, backup create in snapshot mode, replication create, notify
matchers create, sdn zones/fabrics create/update (applied by `sdn apply`), `pool vnet` (adding).

In scripts, check the target first and then pass `--yes`.

## SSH host keys

`console` and `cluster update` use SSH. Host keys are checked strictly:

- A host that is **not in** `~/.ssh/known_hosts` is refused; nothing runs on it. The error shows
  the fingerprint the host presented.
- A host whose key has **changed** is always refused. The error shows both fingerprints and the
  file and line of the known entry.
- Trust on first use is opt-in: `--accept-new-host-keys` (one run) or
  `ssh_host_key_policy: accept-new` (one environment). A changed key is still refused.

Add each node's key once, after checking it on a channel you already trust:

```bash
# 1. On the node itself (console, IPMI, or an SSH session you already trust):
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
# 2. On your workstation: fetch the key into a private file and show its fingerprint
key=$(mktemp)
ssh-keyscan -t ed25519 -p 22 192.0.2.11 > "$key"
ssh-keygen -lf "$key"
# 3. Only if both fingerprints are identical:
cat "$key" >> ~/.ssh/known_hosts; rm -f "$key"
```

The CLI connects to the node IPs that the cluster reports (`pvecli cluster` lists them), so add the
entry for that IP. After reinstalling a node, verify the new fingerprint, remove the old entry with
`ssh-keygen -R <node-ip>`, and add the new one.

## Permissions

| Permission | Required for |
|------------|--------------|
| `VM.Audit` | list, info, status, snapshot list |
| `VM.PowerMgmt` | start, stop, shutdown, reboot, vm suspend, vm resume |
| `VM.Snapshot` | snapshot create/delete; rollback also with `VM.Snapshot.Rollback` alone |
| `VM.Clone`, `VM.Allocate` | vm clone, vm template |
| `VM.Allocate` | vm destroy; lxc create (plus `Datastore.AllocateSpace` on the storage, and `Sys.Modify` on `/` for `--privileged`) |
| `VM.Config.Disk` | vm disk resize, lxc resize |
| `VM.Migrate` | vm migrate |
| `Sys.Console` | HA rules create/update/delete, ha migrate |
| `VM.Backup`, `Datastore.AllocateSpace` | backup create |
| `VM.GuestAgent.Audit` / `VM.GuestAgent.Unrestricted` | agent read commands; `agent exec` needs `VM.GuestAgent.Unrestricted` |
| `Sys.Audit` | cluster, Ceph, SAN, APT history, firewall options, tasks of other users |
| `Sys.Syslog` | node journal and API access log |
| `Sys.Modify` | datacenter options, node network and firewall, HA maintenance, Ceph flags and restarts |
| `Datastore.Allocate` | storage add/set, backup delete |
| `SDN.Audit` / `SDN.Allocate` | read or change SDN zones and fabrics |

Proxmox VE checks the permissions; the table is a guide. The command pages list details.

## Changes between versions

Breaking changes (confirmations, strict SSH host keys, waiting for tasks, `--node`) and migration
steps are in `docs/release-notes.md` in the pvecli repository.
