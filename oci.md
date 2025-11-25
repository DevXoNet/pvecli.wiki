# oci

OCI (Open Container Initiative) image operations for Proxmox VE 9.1+.

## Overview

The `oci` command provides operations for managing OCI container images in Proxmox VE. OCI images are Docker/Podman compatible container images that can be used to create LXC containers.

**Note**: OCI containers themselves are managed via standard LXC commands. This command is only for querying image information.

## Subcommands

### oci tags

Query available tags for an OCI image repository.

```bash
pvecli oci tags <node> <repository>
```

#### Arguments

| Argument | Description |
|----------|-------------|
| `node` | Node name where to query the registry |
| `repository` | OCI image repository name |

#### Examples

```bash
# Query nginx tags from Docker Hub
pvecli oci tags node01 nginx

# Query with full repository path
pvecli oci tags node01 docker.io/library/nginx

# Query from GitHub Container Registry
pvecli oci tags node01 ghcr.io/linuxserver/nginx
```

#### Output Example (JSON)

```json
{
  "repository": "nginx",
  "node": "node01",
  "tags": [
    "latest",
    "1.25",
    "1.25.3",
    "alpine",
    "mainline"
  ]
}
```

### oci images

List OCI images stored as tar files in template storages.

```bash
pvecli oci images [storage]
```

#### Arguments

| Argument | Description |
|----------|-------------|
| `storage` | Optional: Filter by specific storage name |

#### Examples

```bash
# List all OCI images across all storages
pvecli oci images

# List OCI images in specific storage
pvecli oci images NFStorage

# List OCI images in local storage
pvecli oci images local
```

#### Output Example (JSON)

```json
{
  "count": 2,
  "images": [
    {
      "storage": "local",
      "volid": "local:vztmpl/nginx-latest.tar",
      "size": 142857216,
      "format": "tar"
    },
    {
      "storage": "NFStorage",
      "volid": "NFStorage:vztmpl/alpine-3.18.tar",
      "size": 7340032,
      "format": "tar"
    }
  ]
}
```

## OCI Image Formats

OCI images in Proxmox are stored as **tar files** in template storages. This distinguishes them from traditional LXC templates which use compressed formats (txz, tzst, tgz).

### Storage Requirements

- Storage must have **Container template** (`vztmpl`) content type enabled
- Images are stored in tar format
- Shared storages (NFS, CIFS) are supported

## Creating OCI Containers

Once you have OCI images, create containers using standard LXC commands:

```bash
# Create container from OCI image
pct create 100 local:vztmpl/nginx-latest.tar \
  --hostname nginx-container \
  --memory 512 \
  --rootfs local-lvm:8

# Start the container
pvecli start 100
```

## Proxmox VE Version Requirements

- **Proxmox VE 9.1+** required for OCI support
- Earlier versions do not support OCI container images

## Use Cases

### 1. Query Available Tags

Before pulling an image, check available tags:

```bash
pvecli oci tags node01 postgres
```

### 2. List Downloaded Images

Check which OCI images are already available:

```bash
pvecli oci images
```

### 3. Storage Management

List images in specific storage to manage space:

```bash
pvecli oci images NFStorage
```

## Differences: OCI vs LXC Templates

| Feature | OCI Images | LXC Templates |
|---------|-----------|---------------|
| Format | tar | txz, tzst, tgz |
| Source | Docker Hub, registries | Proxmox template repository |
| Compatibility | Docker/Podman compatible | LXC native |
| Command | `pvecli oci images` | `pvecli lxc templates` |

## Troubleshooting

### No OCI Images Found

If `pvecli oci images` returns no results:

1. **Check Proxmox version**: OCI support requires PVE 9.1+
2. **Verify storage**: Ensure storage has `vztmpl` content type enabled
3. **Download images**: Use Proxmox web UI or API to download OCI images

### Cannot Query Tags

If `pvecli oci tags` fails:

1. **Check node connectivity**: Ensure node can reach the registry
2. **Verify repository name**: Use full path (e.g., `docker.io/library/nginx`)
3. **Check firewall**: Ensure outbound HTTPS (443) is allowed

## Related Commands

- [lxc](lxc) - LXC container operations and templates
- [list](list) - List all VMs and containers
- [start](start) - Start containers

## References

- [Proxmox VE OCI Support](https://pve.proxmox.com/wiki/Linux_Container#OCI_Container_Images)
- [Open Container Initiative](https://opencontainers.org/)
- [Docker Hub](https://hub.docker.com/)
