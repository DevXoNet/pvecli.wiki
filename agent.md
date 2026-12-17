# agent

Interact with QEMU Guest Agent running inside VMs.

## Prerequisites

The QEMU Guest Agent must be installed and running inside the VM:

**Linux (Debian/Ubuntu):**
```bash
apt-get install qemu-guest-agent
systemctl start qemu-guest-agent
systemctl enable qemu-guest-agent
```

**Linux (RHEL/CentOS):**
```bash
yum install qemu-guest-agent
systemctl start qemu-guest-agent
systemctl enable qemu-guest-agent
```

**Windows:**
1. Mount virtio-win ISO
2. Install virtio-serial driver from Device Manager
3. Run guest-agent installer from ISO

## Enable Guest Agent in Proxmox

```bash
qm set <vmid> --agent 1
```

Or in Proxmox Web UI: VM → Options → QEMU Guest Agent → Enable

## Commands

### agent ping

Check if the QEMU Guest Agent is running and responding.

```bash
pvecli agent ping <vmid>
```

**Example:**
```bash
pvecli agent ping 100
# Output: VM 100: guest agent is running
```

**Output (JSON):**
```json
{
  "vmid": "100",
  "status": "agent is running"
}
```

---

### agent network

Get network interfaces, IP addresses, and MAC addresses from the guest.

```bash
pvecli agent network <vmid>
```

**Example:**
```bash
pvecli agent network 100
```

**Output (Text):**
```
Network interfaces for VM 100:

Interface: lo
  IP Addresses:
    - 127.0.0.1/8 (ipv4)
    - ::1/128 (ipv6)

Interface: eth0
  MAC: 00:50:56:00:00:01
  IP Addresses:
    - 192.168.1.100/24 (ipv4)
    - fe80::250:56ff:fe00:1/64 (ipv6)
```

**Output (JSON):**
```json
[
  {
    "name": "eth0",
    "hardware-address": "00:50:56:00:00:01",
    "ip-addresses": [
      {
        "ip-address": "192.168.1.100",
        "ip-address-type": "ipv4",
        "prefix": 24
      }
    ]
  }
]
```

**Use Cases:**
- Get VM IP address without SSH
- Network inventory
- Automation scripts
- Monitoring

---

### agent osinfo

Get operating system information from the guest.

```bash
pvecli agent osinfo <vmid>
```

**Example:**
```bash
pvecli agent osinfo 100
```

**Output (Text):**
```
OS Information for VM 100:

  OS Name: Ubuntu
  Pretty Name: Ubuntu 22.04.3 LTS
  Version: 22.04.3 LTS (Jammy Jellyfish)
  Version ID: 22.04
  Kernel: 5.15.0-91-generic
  Kernel Version: #101-Ubuntu SMP Tue Nov 14 13:30:08 UTC 2023
  Architecture: x86_64
```

**Output (JSON):**
```json
{
  "name": "Ubuntu",
  "pretty-name": "Ubuntu 22.04.3 LTS",
  "version": "22.04.3 LTS (Jammy Jellyfish)",
  "version-id": "22.04",
  "kernel-release": "5.15.0-91-generic",
  "kernel-version": "#101-Ubuntu SMP Tue Nov 14 13:30:08 UTC 2023",
  "machine": "x86_64"
}
```

**Use Cases:**
- OS inventory
- Compliance checking
- Patch management
- Documentation

---

### agent fsinfo

Get filesystem information including mount points and disk usage.

```bash
pvecli agent fsinfo <vmid>
```

**Example:**
```bash
pvecli agent fsinfo 100
```

**Output (Text):**
```
Filesystem information for VM 100:

Mount: /
  Device: /dev/sda1
  Type: ext4
  Total: 50.00 GB
  Used: 15.23 GB

Mount: /home
  Device: /dev/sda2
  Type: ext4
  Total: 100.00 GB
  Used: 45.67 GB
```

**Output (JSON):**
```json
[
  {
    "name": "/dev/sda1",
    "mountpoint": "/",
    "type": "ext4",
    "total-bytes": 53687091200,
    "used-bytes": 16357785600
  }
]
```

**Use Cases:**
- Disk space monitoring
- Capacity planning
- Alerting
- Automation

---

### agent exec

Run a program inside the guest. The arguments are the program and its argv, not a shell line. Pass an absolute path. `bash -c` is the way to run a shell pipeline.

```bash
pvecli agent exec <vmid> <program> [args...]
```

The guest agent has to allow `guest-exec`. Some images blacklist it.

#### Enable guest-exec

**Linux (Debian/Ubuntu):**
```bash
# Edit /etc/default/qemu-guest-agent
sudo nano /etc/default/qemu-guest-agent

# Remove 'guest-exec' and 'guest-exec-status' from BLACKLIST_RPC
BLACKLIST_RPC=guest-file-open,guest-file-close,guest-file-read,guest-file-write,guest-file-seek,guest-file-flush

# Restart agent
sudo systemctl restart qemu-guest-agent
```

**Linux (RHEL/CentOS/AlmaLinux):**
```bash
# Edit /etc/sysconfig/qemu-ga
sudo nano /etc/sysconfig/qemu-ga

# Add 'guest-exec' and 'guest-exec-status' to FILTER_RPC_ARGS (--allow-rpcs)
# Find the line with FILTER_RPC_ARGS and add:
FILTER_RPC_ARGS="--allow-rpcs=guest-sync-delimited,guest-sync,guest-ping,guest-get-time,guest-set-time,guest-info,guest-shutdown,guest-fsfreeze-status,guest-fsfreeze-freeze,guest-fsfreeze-thaw,guest-fstrim,guest-network-get-interfaces,guest-get-vcpus,guest-get-fsinfo,guest-set-user-password,guest-get-host-name,guest-get-timezone,guest-get-osinfo,guest-exec,guest-exec-status"

# Restart agent
sudo systemctl restart qemu-guest-agent
```

#### Examples

**Simple command:**
```bash
pvecli agent exec 100 ls /root
```

**Command with arguments:**
```bash
pvecli agent exec 100 df -h
```

**Multiple commands:**
```bash
pvecli agent exec 100 bash -c "uptime && free -h"
```

**Output (Text):**
```
 14:23:45 up 5 days,  3:21,  0 users,  load average: 0.00, 0.01, 0.05
              total        used        free      shared  buff/cache   available
Mem:          3.8Gi       1.2Gi       1.5Gi        12Mi       1.1Gi       2.4Gi
Swap:         2.0Gi          0B       2.0Gi
```

**Output (JSON):**
```json
{
  "exitcode": 0,
  "out-data": " 14:23:45 up 5 days,  3:21,  0 users,  load average: 0.00, 0.01, 0.05\n",
  "exited": true
}
```

**Use Cases:**
- Remote command execution
- Automation scripts
- Configuration management
- Health checks
- Log collection

---

### agent time

Read the guest clock through the QEMU guest agent. Proxmox VE 9.3 can also push the host time into the guest after resume, hibernation, snapshot, live migration, and RAM rollback when `sync-time-on-resume` is enabled.

```bash
pvecli agent time 230
pvecli guest config 230 --set agent=enabled=1,sync-time-on-resume=1
```

## Security Considerations

### guest-exec Risks

Enabling `guest-exec` allows **arbitrary command execution** inside the VM. Only enable if:

1. ✅ You trust all users with Proxmox API access
2. ✅ You have proper authentication/authorization
3. ✅ You understand the security implications
4. ✅ You monitor command execution

### Best Practices

1. **Minimal Permissions** - Only enable required commands
2. **Audit Logging** - Log all guest-exec usage
3. **Network Isolation** - Isolate VMs with guest-exec enabled
4. **Regular Updates** - Keep qemu-guest-agent updated
5. **Firewall Rules** - Restrict Proxmox API access

---

## Troubleshooting

### Agent not responding

```bash
pvecli agent ping 100
# Error: guest agent not responding
```

**Solutions:**
1. Check if agent is installed: `systemctl status qemu-guest-agent`
2. Check if agent is enabled in Proxmox: `qm config 100 | grep agent`
3. Restart agent: `systemctl restart qemu-guest-agent`
4. Check VM logs: `journalctl -u qemu-guest-agent`

### Command disabled error

```bash
pvecli agent exec 100 ls
# Error: The command guest-exec has been disabled for this instance
```

**Solution:** Enable guest-exec in guest agent configuration (see above)

### Timeout error

```bash
pvecli agent exec 100 sleep 60
# Error: command execution timeout
```

**Solution:** Command takes longer than 15 seconds. Use background execution or increase timeout.

---

## Comparison with SSH

| Feature | Guest Agent | SSH |
|---------|-------------|-----|
| **Network Required** | ❌ No | ✅ Yes |
| **Credentials** | ❌ No | ✅ Yes |
| **Works without IP** | ✅ Yes | ❌ No |
| **Interactive Shell** | ❌ No | ✅ Yes |
| **File Transfer** | ❌ Limited | ✅ Yes |
| **Security** | ⚠️ API-based | ✅ SSH keys |
| **Use Case** | Automation | Interactive |

---

## API Endpoints

- `POST /nodes/{node}/qemu/{vmid}/agent/ping`
- `GET /nodes/{node}/qemu/{vmid}/agent/network-get-interfaces`
- `GET /nodes/{node}/qemu/{vmid}/agent/get-osinfo`
- `GET /nodes/{node}/qemu/{vmid}/agent/get-fsinfo`
- `POST /nodes/{node}/qemu/{vmid}/agent/exec`
- `GET /nodes/{node}/qemu/{vmid}/agent/exec-status`
- `GET /nodes/{node}/qemu/{vmid}/agent/get-time`

---

## See Also

- [info](info.md) - VM configuration
- [status](status.md) - VM status
- [console](console.md) - Interactive console
- [list](list.md) - List VMs
