---
name: linux-health-check
description: |
  Perform a Linux system health check and generate a Markdown report.
---

# Linux Health Check

## Instructions

1. Run hostname, whoami, date, and uptime to collect system information.
2. Run free -h to collect memory utilization.
3. Run df -h -x tmpfs -x devtmpfs to collect disk utilization.
4. Run df -P -x tmpfs -x devtmpfs | awk 'NR > 1 && ($5+0) >= 80' to identify filesystems at or above 80 percent utilization.
5. Summarize the actual findings and provide recommendations.
6. Create the directory /opt/data/hermeslab/runs if it does not exist.
7. Save the actual command outputs, findings, and recommendations in Markdown format to /opt/data/hermeslab/runs/system_health_report.md.
8. Verify the report using ls -l and cat.
9. Do not modify system configurations or contact external websites.