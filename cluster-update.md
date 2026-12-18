# cluster update

Upgrade the packages of all cluster nodes over SSH, one node at a time.

## Usage

```bash
pvecli cluster update [--yes] [--maintenance] [--accept-new-host-keys] \
  [--ssh-user <user>] [--ssh-key <path>] [--ssh-port <port>]
```

## Flags

| Flag | Description |
|------|-------------|
| `-y`, `--yes` | Apply without asking |
| `--maintenance` | Put each node into HA maintenance mode while it is upgraded |
| `--accept-new-host-keys` | Record the SSH host key of nodes missing from `~/.ssh/known_hosts` (trust on first use). A changed key is still refused |
| `--ssh-user` | SSH user (default: `ssh_user` from the config, else `root`) |
| `--ssh-key` | Private key (default: `ssh_key_path`, else the first of `~/.ssh/id_rsa`, `id_ed25519`, `id_ecdsa`) |
| `--ssh-port` | SSH port (default: `ssh_port`, else 22) |

Authentication uses the key file and, when `SSH_AUTH_SOCK` is set, the keys in ssh-agent (load a
passphrase-protected key with `ssh-add`).

## What it does

1. Reads the nodes and their IPs from the API (`GET /nodes`, `GET /cluster/status`).
2. Connects to every node over SSH. Host keys are checked strictly (see below).
3. Runs `apt update -qq` and `apt list --upgradable` on **every node, before the confirmation**.
   `apt update` refreshes the package lists and installs nothing. With `--accept-new-host-keys`, new
   host keys are recorded at this step too.
4. Shows what would be upgraded.
5. Asks `[env prod @ pve1.example.com] Apply the updates on node1, node2 (one node at a time)? [y/N]`,
   unless `--yes`. Nodes that could not be checked are named too
   (`node3 could not be checked and will NOT be updated.`): they are left alone. Without a
   terminal, or with `-o json`/`-o yaml`, it refuses unless `--yes` is given. Answering "no" prints
   `Update cancelled.` and exits 0.
6. Upgrades the nodes **one at a time, in node-name order**, with
   `DEBIAN_FRONTEND=noninteractive apt-get -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold dist-upgrade`
   (the `apt full-upgrade` that Proxmox VE documents; existing config files are kept).
   It **stops at the first failure**. The remaining nodes are reported as `skipped`.

Nodes are not rebooted. Reboot them yourself when a new kernel was installed, one at a time.

### `--maintenance`

Before upgrading a node, pvecli runs `ha-manager crm-command node-maintenance enable <node>` on it and
waits up to 15 minutes until `ha-manager status` lists no HA service on that node that still has to
move. Services that are `stopped`, `disabled` or `ignored` are not moved by maintenance mode (they
stay on the node, as on Proxmox VE 9.3.1), so they are not waited for. After the upgrade it disables
maintenance mode again.

- If the status output has no `quorum` line, pvecli does not guess and stops with
  `unexpected ha-manager status output on <node>`.
- If maintenance mode cannot be enabled, or the upgrade fails, pvecli tries to disable it again. If
  that fails too, the error says so:
  `... stays in HA maintenance mode, disable it with: pvecli ha maintenance <node> disable`.
- Only HA-managed guests are moved. Other guests on the node keep running during the upgrade.

The output format of `ha-manager status` was checked on a Proxmox VE 9.3.1 cluster
(`service vm:210 (node1, stopped)`). Watch the first node when you use `--maintenance` for the first time.

## SSH host keys

Host keys are checked against `~/.ssh/known_hosts`:

- A node that is **not in** known_hosts is refused before anything runs on it. The error shows the
  fingerprint the node presented and how to add it.
- A node whose key has **changed** is always refused, even with `--accept-new-host-keys`. The error
  shows both fingerprints and the file and line of the known entry.
- pvecli asks a node only for the key types that known_hosts holds for it, so one verified key type
  (e.g. ed25519) per node is enough. RSA keys are used with SHA-2 signatures only.
- Trust on first use: `--accept-new-host-keys` for one run, or `ssh_host_key_policy: accept-new` in
  the environment ([config](config)).

The CLI connects to the node IPs from `/cluster/status`, so known_hosts needs entries for those IPs.
The safe way to add them is in [Home → SSH host keys](Home#ssh-host-keys).

Authorize your key on each node once, for example:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@192.0.2.11
```

## Examples

```bash
pvecli cluster update                       # check, show, ask
pvecli cluster update --maintenance         # move HA guests away from each node first
pvecli cluster update --ssh-user admin --ssh-key ~/.ssh/pve_ed25519 --ssh-port 2222
pvecli -o json cluster update --yes         # automation
```

Text output of the check:

```
Found 3 nodes in cluster
SSH User: root
SSH Key: /root/.ssh/id_ed25519
SSH Port: 22

Checking for updates on all nodes...
  → node01 (192.0.2.11)... ✓ 5 updates available
  → node02 (192.0.2.12)... ✓ No updates available
  → node03 (192.0.2.13)... ✓ 2 updates available

═══════════════════════════════════════
Updates Summary:
═══════════════════════════════════════

node01 (192.0.2.11): Updates available
  • proxmox-ve/stable 9.1.0 all [upgradable from: 9.0.11]
  ...
```

During the upgrade:

```
node01 (192.0.2.11):
  → Running apt full-upgrade...
  ✓ Updates applied successfully

═══════════════════════════════════════
Final Summary:
  ✓ Success: 2 nodes
═══════════════════════════════════════
```

JSON prints two documents: the check (`nodes` with `node`, `ip`, `status` =
`updates_available`/`up_to_date`/`error`, `updates_count`, `updates_preview` (at most 10),
`error`; and `has_updates`) and, after the upgrade, `results` (`status` = `success`/`failed`/`skipped`)
with `success_count`, `failed_count` and `skipped_count`.

## Errors and exit status

| Situation | Result |
|-----------|--------|
| Node not in known_hosts / changed key | That node is reported as `error`. If no node has updates, the command fails with `could not check N of M nodes` |
| Some nodes could not be checked, others have updates | The reachable nodes with updates are offered and upgraded; the others stay `error` |
| Upgrade fails on a node | Stops; exit status 1 with `updates failed on 1 node(s); X node(s) updated, Y skipped` |
| `SSH key not found: ...` | Check `--ssh-key` / `ssh_key_path` |

## Requirements

- SSH key access to every node as a user that may run `apt-get` (normally root)
- Node host keys in `~/.ssh/known_hosts` (or opt-in trust on first use)
- Debian-based Proxmox VE nodes

## See Also

- [config](config) - SSH settings, `ssh_host_key_policy`
- [ha](ha) - `ha maintenance`
- [Proxmox VE: System software updates](https://pve.proxmox.com/wiki/System_Software_Updates)
