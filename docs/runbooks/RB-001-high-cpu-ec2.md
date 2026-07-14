# Runbook: EC2 High CPU Utilisation

**ID:** RB-001  
**Severity:** P2  
**Last Updated:** 2026-06-21  
**Owner:** DevOps Team  

---

## Overview
EC2 CPU utilisation exceeds the alarm threshold (70%) for a sustained period.
This is typically caused by a runaway process, traffic spike, or resource leak.
On a t2.micro instance, sustained high CPU also exhausts CPU credits, causing
performance degradation even after the offending process ends.

---

## Symptoms
- CloudWatch alarm "High-CPU-*" transitions to IN ALARM state
- SNS email notification received from devops-alerts topic
- Application response times increase noticeably
- SSH connection to instance feels slow

---

## Impact
- Web application response times degraded
- Other processes on the instance starved of CPU
- t2.micro CPU credits depleted — sustained performance drop

---

## Immediate Actions (First 5 Minutes)

1. Acknowledge the ticket in Znuny — assign to yourself
2. SSH into the affected instance:
   ```bash
   ssh -i ~/.ssh/id_rsa ubuntu@<INSTANCE_PUBLIC_IP>
   ```
3. Check if the instance is still responsive — if SSH times out, proceed to Investigation Step 4
4. Run a quick top snapshot:
   ```bash
   top -bn1 | head -20
   ```
5. Identify the top CPU-consuming process from the output

---

## Investigation Steps

1. Check current CPU usage in real time:
   ```bash
   top -d 2
   # Press P to sort by CPU — watch for sustained >90% processes
   # Press q to quit
   ```

2. Check which process is consuming CPU:
   ```bash
   ps aux --sort=-%cpu | head -10
   ```

3. Check if it is a known application process:
   ```bash
   # Is it Apache?
   systemctl status apache2
   # Is it the CloudWatch agent?
   systemctl status amazon-cloudwatch-agent
   # Is it a cron job?
   grep CRON /var/log/syslog | tail -20
   ```

4. If SSH is unresponsive — check via AWS Console:
   - EC2 → Instances → select instance → Actions → Monitor and troubleshoot → Get system log
   - Look for kernel panics or OOM killer messages

5. Check CPU credit balance (t2.micro specific):
   - CloudWatch → Metrics → EC2 → CPUCreditBalance
   - If balance is 0, performance is throttled regardless of process fix

---

## Resolution Steps

### Cause A: Runaway application process
1. Get the PID from the `ps` output
2. Kill the process gracefully first:
   ```bash
   sudo kill -15 <PID>
   ```
3. Wait 10 seconds — check if CPU drops
4. If still running, force kill:
   ```bash
   sudo kill -9 <PID>
   ```
5. Restart the application service properly:
   ```bash
   sudo systemctl restart apache2
   ```

### Cause B: Legitimate traffic spike
1. Check Apache access logs for traffic volume:
   ```bash
   tail -100 /var/log/apache2/access.log | awk '{print $1}' | sort | uniq -c | sort -rn
   ```
2. If spike is legitimate — consider scaling up instance type via AWS Console
3. Notify stakeholders that increased load is being investigated

### Cause C: Cron job running unexpectedly
1. Check cron logs:
   ```bash
   grep CRON /var/log/syslog | grep -v "session\|pam" | tail -30
   ```
2. Identify the offending cron job
3. Comment it out temporarily:
   ```bash
   crontab -e
   # Add # at the start of the offending line
   ```
4. Investigate and fix the script before re-enabling

---

## Verification
- CloudWatch alarm returns to OK state (check CloudWatch → Alarms)
- `top` shows CPU below 50% with no runaway processes
- Application responds normally — test with `curl http://<IP>/health`
- SNS OK notification received via email

---

## Escalation

| Condition | Escalate To | Contact Method |
|-----------|-------------|----------------|
| SSH unresponsive and console log shows kernel panic | Senior Engineer | Slack #incidents |
| CPU does not drop after killing identified process | Senior Engineer | Slack #incidents |
| CPU credits at 0 and business impact ongoing | Engineering Lead | Phone |

---

## Prevention
- Set CPU alarm threshold to 70% with 2-of-3 datapoints to catch issues early
- Monitor CPU credit balance with a separate alarm at credit balance < 20
- Review cron jobs monthly to remove unused scheduled tasks
- For high-traffic workloads — use c5.large or larger instead of t2.micro

---

## Related Runbooks
- [RB-002 — Pipeline Failure](./RB-002-pipeline-failure.md)
- [RB-005 — Disk Space Critical](./RB-005-disk-space-critical.md)

---

## Revision History

| Date | Author | Change |
|------|--------|--------|
| 2026-06-21 | DevOps Team | Initial version |
