# top

Real-time monitoring of VMs and containers with live statistics and visual graphs.

## Usage

```bash
# Start monitoring with default settings (5 s refresh, sorted by ID)
pvecli top

# Custom refresh interval
pvecli top --interval 5

# Sort by different metrics
pvecli top --sort-by cpu    # Sort by CPU usage
pvecli top --sort-by mem    # Sort by memory usage
pvecli top --sort-by disk   # Sort by total disk I/O since guest start
pvecli top --sort-by net    # Sort by total network I/O since guest start
pvecli top --sort-by id     # Sort by VM ID (default)
```

## Parameters

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--interval` | `-i` | int | 5 | Refresh interval in seconds |
| `--sort-by` | `-s` | string | id | Sort by: cpu, mem, disk, net, id |

## Display

### Header
```
╔════════════════════════════════════════════════════════════════════════════════════════════════╗
║  PVECLI TOP - Real-time VM/Container Monitor                                                   ║
║  Refresh: 2s | Sort: cpu        | Time: 2025-11-06 12:20:15                                   ║
╚════════════════════════════════════════════════════════════════════════════════════════════════╝
```

### Summary
```
VMs/CTs: 15 total, 12 running | Avg CPU: 25.3% | Total Memory: 48.5GB / 128GB (37.9%)
```

### Statistics Table

| Column | Description |
|--------|-------------|
| ID | VM/Container ID |
| NAME | VM/Container name |
| NODE | Proxmox node |
| TYPE | VM or CT (container) |
| STATUS | RUN, STOP, PAUSE |
| CPU% | CPU usage percentage |
| CPU | Visual bar graph of CPU usage |
| MEMORY | Used/Total memory |
| MEM% | Visual bar graph of memory usage |
| DISK I/O | Read/write rate per second |
| NET I/O | Receive/send rate per second |

### Example Output

```
ID    NAME           NODE    TYPE  STATUS  CPU%   CPU                    MEMORY           MEM%                   DISK I/O                NET I/O
105   nginx-proxy    node03  CT    ✓ RUN   5.2    █░░░░░░░░░ 5.2%       512MB/2.0GB      ██░░░░░░░░ 25.0%      R:12KB/s W:40KB/s       ↓85KB/s ↑60KB/s
230   k8s-master     node04  VM    ✓ RUN   45.2   ████████░░ 45.2%      4.2GB/8.0GB      █████░░░░░ 52.5%      R:1.2MB/s W:850KB/s     ↓2.5MB/s ↑1.8MB/s
231   test-vm        node04  VM    ✗ STOP  -      -                     -                -                      -                       -
500   web-server     node01  VM    ✓ RUN   12.5   ██░░░░░░░░ 12.5%      2.1GB/4.0GB      █████░░░░░ 52.5%      R:450KB/s W:120KB/s     ↓850KB/s ↑420KB/s
```

## Features

### Real-time Updates
- Auto-refresh at specified interval
- Live statistics from Proxmox API
- No caching - always current data

### Visual Graphs
- **CPU bars**: `████████░░ 45.2%`
- **Memory bars**: `█████░░░░░ 52.5%`
- Color-coded status indicators

### Sorting Options
- **CPU**: Highest CPU usage first
- **Memory**: Highest memory usage first
- **Disk**: Highest disk I/O first
- **Network**: Highest network traffic first
- **ID**: Numerical order by VM ID

### Metrics Tracked

#### CPU
- Current CPU usage percentage
- Number of CPU cores allocated
- Visual bar graph

#### Memory
- Used memory
- Total allocated memory
- Usage percentage with bar graph

#### Disk I/O
- Total bytes read
- Total bytes written
- Cumulative since VM start

#### Network I/O
- Total bytes received (download)
- Total bytes sent (upload)
- Cumulative since VM start

## Examples

### Monitor with 5-second refresh
```bash
pvecli top --interval 5
```

### Sort by memory usage
```bash
pvecli top --sort-by mem
```

### Sort by network traffic
```bash
pvecli top --sort-by net
```

### Quick CPU check
```bash
pvecli top --interval 1 --sort-by cpu
```

## Keyboard Controls

- **q** or **Ctrl+C** - Exit monitoring

`top` switches the terminal to cbreak mode with `stty -F /dev/tty` (GNU coreutils) and restores it on exit. It needs an interactive terminal.

## Notes

### Performance
- One `GET /cluster/resources` request per refresh, whatever the cluster size
- Recommended interval: 2-5 seconds

### Stopped VMs
- Shown with status `✗ STOP`
- No rates displayed
- Sorted like the other guests (by ID by default)

### Data Accuracy
- Values come from the Proxmox VE resource list, which is updated every few seconds
- The disk and network columns show rates per second, computed from two refreshes (empty in the first one)
- `--sort-by disk|net` sorts by the totals since the guest started, not by the current rate
- CPU and memory are current values

## API Endpoints

```
GET /api2/json/cluster/resources
```

## Required Permissions

- `VM.Audit` - View VM/container information and statistics

## Comparison with Other Tools

| Feature | pvecli top | Proxmox Web UI | htop |
|---------|-----------|----------------|------|
| Real-time monitoring | ✅ | ✅ | ✅ |
| Cluster-wide view | ✅ | ❌ | ❌ |
| CLI-based | ✅ | ❌ | ✅ |
| Network I/O | ✅ | ✅ | ❌ |
| Disk I/O | ✅ | ✅ | ❌ |
| Visual graphs | ✅ | ✅ | ✅ |
| Sorting options | ✅ | ✅ | ✅ |

## Troubleshooting

### High CPU usage
If `pvecli top` uses too much CPU, increase refresh interval:
```bash
pvecli top --interval 10
```

### Connection timeouts
For large clusters, increase timeout in config or reduce refresh rate.

### Missing statistics
- Ensure VMs are running
- Check API token permissions
- Verify network connectivity

## See Also

- [list](list) - List all VMs and containers
- [info](info) - Detailed VM information
- [status](status) - Quick status check
- [cluster](cluster) - Cluster overview
