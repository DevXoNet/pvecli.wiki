# console

Open a console to a VM or container. The node is found automatically.

## Usage

```bash
pvecli console <vmid/ctid> [flags]
```

| Mode | Flag | What it does | Needs SSH |
|------|------|--------------|-----------|
| Browser (default) | – | Prints the noVNC URL of the Proxmox VE web UI and opens it | no |
| Terminal | `-t`, `--terminal` | SSH to the node and run `qm terminal <vmid>` (VM) or `pct enter <ctid>` (container) | node |
| VNC viewer | `-v`, `--vncviewer` | SSH tunnel to the VM's TCP VNC port and a local VNC client | node |
| SSH | `--ssh` | SSH to the guest's IP; falls back to the node when the IP is unknown | guest or node |

## Flags

| Flag | Description |
|------|-------------|
| `-b`, `--browser` | Open the browser automatically (browser mode; default true). `--browser=false` only prints the URL |
| `-u`, `--user` | SSH user (default: `ssh_user` from the config, else `root`) |
| `-k`, `--key` | SSH key (default: `ssh_key_path`, else the first of `~/.ssh/id_rsa`, `id_ed25519`, `id_ecdsa`) |
| `-p`, `--port` | SSH port (default: `ssh_port`, else 22) |
| `-l`, `--local-port` | Local tunnel port, VNC viewer mode (default 5900) |
| `-r`, `--remote-port` | Remote VNC port, VNC viewer mode (default: from the VM's `args: -vnc`) |
| `--accept-new-host-keys` | Record the host key of a host missing from known_hosts (trust on first use); a changed key is still refused |

## Browser mode

```bash
pvecli console 240
pvecli console 240 --browser=false
```

```
Locating instance 240...
noVNC Console URL:
   https://pve1.example.com:8006/?console=kvm&node=node01&novnc=1&vmid=240
```

The URL points to the web UI of the configured `api_url`. The browser logs in to the web UI as
usual. No SSH and no tunnel are used; this mode works for VMs and containers.

## Terminal mode

```bash
pvecli console 240 -t     # VM: qm terminal 240 (serial console)
pvecli console 109 -t     # container: pct enter 109
```

Exit: VM – `Ctrl+O`, then `exit` for the SSH session. Container – `exit` or `Ctrl+D`, then `exit`.

`qm terminal` needs a serial port on the VM (`serial0: socket`) and a guest that uses it. If
`pct enter` fails, pvecli suggests the browser mode or `pct enter` on the node.

## VNC viewer mode

```bash
pvecli console 240 -v
pvecli console 240 -v --local-port 12345 --remote-port 5901
```

Proxmox VE serves consoles through noVNC. QEMU normally has **no TCP VNC port**: it listens on a
local socket with a one-time ticket. This mode works only when the VM has an explicit VNC server in
its config (`args: -vnc 0.0.0.0:<display>`, port 5900+display) or you pass `--remote-port`.
Otherwise pvecli stops with:

```
qemu 240 has no TCP VNC server, so a VNC viewer cannot connect.
Use the noVNC console instead: pvecli console 240
```

When a port exists, pvecli opens `ssh -L localhost:<local-port>:...` to the node and starts the first
installed viewer of `vncviewer`, `vinagre`, `krdc`, `remmina` with `localhost:<local-port>`.
`Ctrl+C` closes the tunnel. Containers have no VNC server.

## SSH mode

```bash
pvecli console 502 --ssh
pvecli console 502 --ssh --user admin --key ~/.ssh/vm_ed25519 --port 2222
```

1. The guest's IPv4 address is read from the QEMU guest agent (VM, first non-loopback IPv4) or
   from the static `ip=` of the container's network config (`dhcp` does not count).
2. The address is validated. pvecli connects to `<user>@<guest-ip>`.
3. If there is no address (no agent, DHCP container, ...), pvecli connects to the **node** instead
   and tells you to run `qm terminal <vmid>` or `pct console <ctid>` there.

Terminal and SSH mode need an interactive terminal
(`console --ssh and --terminal need an interactive terminal`).

## SSH host keys

Every `ssh` that `console` starts gets `-o StrictHostKeyChecking=yes`, which overrides that setting in
your `~/.ssh/config`. Which files and sources ssh trusts (`UserKnownHostsFile`, `VerifyHostKeyDNS`,
`KnownHostsCommand`) still come from your ssh config.

- An unknown host is refused by ssh (`Host key verification failed.`).
- A changed host key is always refused.
- `--accept-new-host-keys` or `ssh_host_key_policy: accept-new` in the environment change the option to
  `StrictHostKeyChecking=accept-new`: an unknown key is recorded, a changed key is still refused.

This applies to nodes **and** to guests in SSH mode. Add node keys as in
[Home → SSH host keys](Home#ssh-host-keys); verify a guest's key the same way, from its own console.

## Examples

```
$ pvecli console 502 --ssh
Locating instance 502...
Getting IP from QEMU Guest Agent...
Found qemu 502 with IP 192.0.2.50
Connecting to root@192.0.2.50:22...

$ pvecli console 240 --ssh
Locating instance 240...
Getting IP from QEMU Guest Agent...
Could not get qemu IP: QEMU guest agent is not running

Falling back to node SSH connection...
After connecting, use:
  qm terminal 240    (for VM console)

Connecting to node node01 (192.0.2.11) as root@192.0.2.11:22...
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Host key verification failed.` | The host is not in known_hosts or its key changed. Add the verified key, or for a new host use `--accept-new-host-keys` |
| `ssh to root@192.0.2.11 failed (exit 255): check that 'ssh root@192.0.2.11' works from this machine` | Test that exact ssh command; check key, user, port |
| `SSH tunnel to ... closed unexpectedly` | Local port in use (`--local-port`), or the node refused the tunnel |
| `... has no TCP VNC server ...` | Use browser mode, or configure `args: -vnc` |
| `No VNC viewer found. Please install one of: [...]` | Install e.g. `tigervnc-viewer`, or connect a client to `localhost:<local-port>` yourself |
| Browser does not open | Open the printed URL manually |
| SSH mode connects to the node | The guest has no reported IP: install/start `qemu-guest-agent` (VM) or give the container a static `ip=` |

## Required Permissions

- Browser mode: the web UI login needs `VM.Console` on the guest
- All modes: `VM.Audit` to locate the guest; SSH modes need SSH access to the node or guest
- SSH mode for VMs: `VM.GuestAgent.Audit` (or `.Unrestricted`) to read the guest IP

## See Also

- [config](config) - SSH settings
- [agent](agent) - guest agent
- [Proxmox VE: noVNC console](https://pve.proxmox.com/wiki/Console)
