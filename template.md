# vm template

Convert a VM into a template. Containers use [lxc template](lxc).

## Usage

```bash
pvecli vm template <vmid> [-y]
```

A template cannot be started, only cloned, and converting it back needs manual work in Proxmox VE.
So the command asks first:

```
[env prod @ pve1.example.com] Convert VM 9000 into a template? This cannot be undone [y/N]
```

Without a terminal, or with `-o json`/`-o yaml`, it refuses unless `--yes` (`-y`) is given.

## Examples

```bash
pvecli vm template 9000
pvecli -o json vm template 9000 --yes
```

Text output:

```
VM 9000 converted to template successfully
```

JSON output:

```json
{
  "action": "template",
  "message": "VM 9000 converted to template successfully",
  "node": "node04",
  "status": "success",
  "vmid": "9000"
}
```

## Preparing a VM

Before converting, inside the guest, for example on Linux:

```bash
apt-get install cloud-init          # if the template uses cloud-init
truncate -s 0 /etc/machine-id       # new machine id per clone
rm -f /etc/ssh/ssh_host_*           # new host keys per clone
```

Then shut the VM down (`pvecli shutdown 9000`) and convert it.

A common convention is to give templates IDs from 9000 up.

## After converting

```bash
pvecli vm clone 9000 --new-id 230 --name web-01
```

## API Endpoints

- `POST /nodes/{node}/qemu/{vmid}/template`

## Required Permissions

- `VM.Allocate` on the VM

## See Also

- [clone](clone), [lxc](lxc), [list](list)
