# Runbook: Disk Space Critical on EC2

**ID:** RB-005  
**Severity:** P2  
**Last Updated:** 2026-06-21  
**Owner:** DevOps Team  

---

## Overview
The root filesystem on an EC2 instance exceeds the critical threshold (85%).
If disk reaches 100%, the OS stops accepting writes — applications crash,
logs stop, and SSH may become unstable.

---

## Symptoms
- disk_check.sh reports CRITICAL state in cron log
- CloudWatch CWAgent disk_used_percent metric above 85%
- Application errors related to "no space left on device"
- Log files stop updating

---

## Impact
- Applications cannot write logs or temporary files
- Database writes may fail if database is on the same volume
- OS instability if /tmp fills up

---

## Immediate Actions (First 5 Minutes)

1. SSH into the instance:
   ```bash
   ssh -i ~/.ssh/id_rsa ubuntu@<INSTANCE_IP>
   ```
2. Check current disk usage:
   ```bash
   df -h
   ```
3. Find the largest directories immediately:
   ```bash
   sudo du -sh /* 2>/dev/null | sort -rh | head -10
   ```
4. Clear obviously safe temporary files:
   ```bash
   sudo rm -rf /tmp/*
   sudo journalctl --vacuum-size=100M
   ```

---

## Investigation Steps

1. Find largest files on the filesystem:
   ```bash
   sudo find / -type f -size +100M 2>/dev/null | xargs ls -lh | sort -k5 -rh
   ```

2. Check log directory sizes:
   ```bash
   sudo du -sh /var/log/*
   sudo du -sh /opt/aws/amazon-cloudwatch-agent/logs/*
   ```

3. Check for large core dump files:
   ```bash
   sudo find /var/crash /tmp -name "*.crash" -o -name "core.*" 2>/dev/null
   ```

4. Check Docker if installed:
   ```bash
   docker system df
   ```

5. Check for zombie processes writing to deleted files:
   ```bash
   sudo lsof +L1 | grep deleted
   ```

---

## Resolution Steps

### Cause A: Apache access logs accumulated
1. Check log size:
   ```bash
   ls -lh /var/log/apache2/
   ```
2. Rotate logs immediately:
   ```bash
   sudo logrotate -f /etc/logrotate.d/apache2
   ```
3. Remove old rotated logs:
   ```bash
   sudo rm /var/log/apache2/*.gz
   sudo rm /var/log/apache2/*.[0-9]
   ```

### Cause B: CloudWatch agent logs too large
1. Check agent log size:
   ```bash
   ls -lh /opt/aws/amazon-cloudwatch-agent/logs/
   ```
2. Truncate the log:
   ```bash
   sudo truncate -s 0 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
   ```
3. Restart the agent:
   ```bash
   sudo systemctl restart amazon-cloudwatch-agent
   ```

### Cause C: /tmp not cleared after stress test or script run
1. Clear tmp safely:
   ```bash
   sudo rm -rf /tmp/*
   ```

### Cause D: Disk is genuinely too small for workload
1. Stop the instance
2. Modify the EBS volume size via AWS Console:
   - EC2 → Volumes → select root volume → Actions → Modify Volume → increase size
3. Start the instance
4. Extend the filesystem:
   ```bash
   sudo growpart /dev/xvda 1
   sudo resize2fs /dev/xvda1
   df -h
   ```

---

## Verification
- `df -h` shows root filesystem below 70%
- disk_check.sh returns exit code 0:
  ```bash
  bash /home/ubuntu/aws-automation-scripts/bash/disk_check.sh
  echo "Exit code: $?"
  ```
- Application writing logs normally:
  ```bash
  tail /var/log/apache2/access.log
  ```

---

## Escalation

| Condition | Escalate To | Contact Method |
|-----------|-------------|----------------|
| Disk at 99%+ and SSH unstable | Senior Engineer | AWS Console Session Manager |
| EBS volume expansion needed > 30GB | Engineering Lead | Approval required for cost |

---

## Prevention
- Set disk_check.sh to run every 30 minutes via cron
- Add CloudWatch alarm on disk_used_percent > 75% for early warning
- Configure logrotate for all application log directories
- Set log retention to 7 days max for development instances

---

## Revision History

| Date | Author | Change |
|------|--------|--------|
| 2026-06-21 | DevOps Team | Initial version |
