# Linux Health Report

## System Information
- Hostname: ecfb86884ef7
- Username: hermes
- Date: Sat Nov 28 18:28:10 UTC 2026
uptime: 166 days, 2 minutes
- Timestamp: Nov 28, 2026, 19:12:08 UTC
- 1-minute load average: 0.91
- 5-minute load average: 0.33
- 15-minute load average: 0.23

## Memory Utilization
```shell
Mem:            60Gi        10Gi       2.8Gi       470Mi        48Gi        50Gi
Swap:          8.0Gi       968Ki       8.0Gi
```

## Disk Utilization
The `df -h` command output indicates that the `/` and `/opt/data` filesystems are at or above 80% utilization:

```shell
Filesystem                         Size  Used Avail Use% Mounted on
overlay                             98G   82G   12G  89% /
/dev/mapper/ubuntu--vg-ubuntu--lv   98G   82G   12G  89% /opt/data
```

## Recommendations
Given the high disk usage, the following recommendations are made:

- **Monitor Disk Usage**: Regularly monitor disk space usage to avoid reaching the maximum capacity.
- **Cleanup Old Files**: Review and clean up old files, especially in the `/` and `/opt/data` directories.
- **Increase Storage Capacity**: Consider increasing the storage capacity by adding more disks or resizing existing ones.