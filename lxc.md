# lxc

LXC (Linux Container) operations and template management.

## Overview

The `lxc` command provides operations for managing LXC containers and templates in Proxmox VE. LXC containers are lightweight, OS-level virtualization that share the host kernel.

## Subcommands

### lxc templates

List LXC container templates available in your Proxmox cluster.

```bash
pvecli lxc templates [storage]
```

#### Arguments

| Argument | Description |
|----------|-------------|
| `storage` | Optional: Filter by specific storage name |

#### Examples

```bash
# List all LXC templates across all storages
pvecli lxc templates

# List templates in local storage
pvecli lxc templates local

# List templates in NFS storage
pvecli lxc templates NFStorage
```

#### Output Example (JSON)

```json
{
  "count": 3,
  "templates": [
    {
      "storage": "local",
      "volid": "local:vztmpl/ubuntu-22.04-standard_22.04-1_amd64.tar.zst",
      "size": 125829120,
      "format": "tzst"
    },
    {
      "storage": "local",
      "volid": "local:vztmpl/debian-12-standard_12.2-1_amd64.tar.zst",
      "size": 118489088,
      "format": "tzst"
    },
    {
      "storage": "NFStorage",
      "volid": "NFStorage:vztmpl/alpine-3.18-default_20230607_amd64.tar.xz",
      "size": 3145728,
      "format": "txz"
    }
  ]
}
```

#### Output Example (Text)

```
No LXC templates found
```

or

```json
{
  "count": 3,
  "templates": [...]
}
```

### lxc template

Convert a container to a template. Proxmox VE 9.3 allows this for containers whose volumes are on LVM. Those templates support full clones, not linked clones.

```bash
pvecli lxc template 200
```

### lxc resize

Resize a container mount point and wait until the task finishes. The command exits with an error if the resize fails.

```bash
pvecli lxc resize 200 --disk rootfs --size +5G
pvecli lxc resize 200 --disk mp0 --size +10G --timeout 300
```

| Flag | Description |
|------|-------------|
| `--disk` | Mount point (default: `rootfs`) |
| `--size` | New size, for example `+5G` |
| `--timeout` | Seconds to wait for the task (default: 300) |

Guest configuration such as `features=nesting=1,mknod=1` is set with [guest config](guest). `mknod` is no longer experimental in Proxmox VE 9.3.

## LXC Template Formats

LXC templates in Proxmox are stored in compressed formats:

| Format | Extension | Description |
|--------|-----------|-------------|
| **tzst** | .tar.zst | Zstandard compression (fastest, modern) |
| **txz** | .tar.xz | XZ compression (high compression ratio) |
| **tgz** | .tar.gz | Gzip compression (legacy, compatible) |

**Note**: OCI images (tar format) are **not** included in this list. Use `pvecli oci images` for OCI images.

## Storage Requirements

To store LXC templates, storage must have:

- **Container template** (`vztmpl`) content type enabled
- Sufficient space for template files (typically 100-500 MB per template)
- Shared storages (NFS, CIFS) supported for cluster-wide access

## Downloading Templates

Templates can be downloaded via Proxmox web UI or command line:

### Via Web UI

1. Navigate to **Datacenter → Storage → [storage] → CT Templates**
2. Click **Templates** button
3. Select and download desired templates

### Via Command Line (on Proxmox node)

```bash
# List available templates
pveam available

# Download Ubuntu template
pveam download local ubuntu-22.04-standard_22.04-1_amd64.tar.zst

# Download Debian template
pveam download local debian-12-standard_12.2-1_amd64.tar.zst
```

## Creating Containers from Templates

Once you have templates, create containers:

```bash
# Create container from template
pct create 100 local:vztmpl/ubuntu-22.04-standard_22.04-1_amd64.tar.zst \
  --hostname ubuntu-container \
  --memory 1024 \
  --rootfs local-lvm:8 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp

# Start the container
pvecli start 100
```

## Use Cases

### 1. Check Available Templates

Before creating containers, verify available templates:

```bash
pvecli lxc templates
```

### 2. Storage-Specific Templates

Check templates in specific storage:

```bash
pvecli lxc templates local
pvecli lxc templates NFStorage
```

### 3. Template Inventory

List all templates for inventory or cleanup:

```bash
pvecli lxc templates --output json > templates.json
```

## Differences: LXC Templates vs OCI Images

| Feature | LXC Templates | OCI Images |
|---------|--------------|------------|
| Format | txz, tzst, tgz | tar |
| Source | Proxmox repository | Docker Hub, registries |
| Compatibility | LXC native | Docker/Podman compatible |
| Command | `pvecli lxc templates` | `pvecli oci images` |
| Compression | Yes (zst, xz, gz) | No (tar only) |

## Common LXC Templates

### Debian-based

- **Ubuntu 22.04 LTS**: `ubuntu-22.04-standard`
- **Ubuntu 20.04 LTS**: `ubuntu-20.04-standard`
- **Debian 12**: `debian-12-standard`
- **Debian 11**: `debian-11-standard`

### Red Hat-based

- **Rocky Linux 9**: `rockylinux-9-default`
- **AlmaLinux 9**: `almalinux-9-default`
- **CentOS Stream 9**: `centos-9-stream-default`

### Other

- **Alpine Linux**: `alpine-3.18-default` (minimal, 3-5 MB)
- **Arch Linux**: `archlinux-base`

## Troubleshooting

### No Templates Found

If `pvecli lxc templates` returns no results:

1. **Download templates**: Use Proxmox web UI or `pveam download`
2. **Check storage**: Verify storage has `vztmpl` content type enabled
3. **Verify permissions**: Ensure API token has storage read permissions

### Template Download Failed

If template download fails:

1. **Check internet**: Ensure Proxmox node has internet access
2. **Verify repository**: Check `pveam available` works
3. **Check space**: Ensure sufficient storage space

### Storage Not Listed

If storage doesn't appear:

1. **Enable vztmpl**: Add `vztmpl` to storage content types
2. **Check storage status**: Ensure storage is active and mounted
3. **Verify shared storage**: For NFS/CIFS, check mount points

## Configuration Example

Enable LXC template storage in Proxmox:

```bash
# Enable vztmpl on local storage
pvesm set local --content vztmpl,backup,iso

# Enable vztmpl on NFS storage
pvesm set NFStorage --content vztmpl,backup
```

## Related Commands

- [oci](oci) - OCI image operations
- [list](list) - List all VMs and containers
- [start](start) - Start containers
- [clone](clone) - Clone containers

## References

- [Proxmox VE LXC Documentation](https://pve.proxmox.com/wiki/Linux_Container)
- [LXC Template Repository](https://www.turnkeylinux.org/)
- [Proxmox Container Templates](https://pve.proxmox.com/wiki/Linux_Container#pct_container_images)
