# Runbook: GitHub Actions Pipeline Failure

**ID:** RB-002  
**Severity:** P2  
**Last Updated:** 2026-06-21  
**Owner:** DevOps Team  

---

## Overview
A GitHub Actions CI/CD pipeline fails, preventing code from reaching the
deployment target. Failures can occur at lint, test, or deploy stages.
Each stage has different resolution paths.

---

## Symptoms
- GitHub Actions workflow shows red X on the Actions tab
- Email notification from GitHub Actions failure
- Application on EC2 not updated after a code push to main
- Team members unable to merge PRs if status checks are required

---

## Impact
- New code changes are not deployed
- If deploy stage fails — previous version remains live (usually acceptable)
- If lint/test stage fails — PR cannot be merged until fixed

---

## Immediate Actions (First 5 Minutes)

1. Go to GitHub → repository → Actions tab
2. Click the failed workflow run
3. Identify which job failed (Lint / Test / Deploy)
4. Click the failed job to see the exact step and error message
5. Do not re-run the pipeline blindly — read the error first

---

## Investigation Steps

1. For Lint failure:
   ```bash
   # Run locally to reproduce
   pip install flake8
   flake8 app.py test_app.py --max-line-length=100
   ```

2. For Test failure:
   ```bash
   # Run locally to reproduce
   pip install -r requirements.txt
   pytest test_app.py -v
   ```

3. For Deploy failure — SSH timeout:
   ```bash
   # Check if EC2 is running
   aws ec2 describe-instances \
     --filters "Name=tag:Name,Values=my-web-server" \
     --query 'Reservations[*].Instances[*].{State:State.Name,IP:PublicIpAddress}' \
     --output table
   ```

4. For Deploy failure — permission denied:
   - Go to GitHub → repository → Settings → Secrets → verify EC2_SSH_KEY, EC2_HOST, EC2_USER exist
   - Check that EC2_HOST matches the current public IP of the instance

5. Check security group allows SSH from GitHub Actions runner IPs:
   - GitHub publishes runner IPs at https://api.github.com/meta
   - Verify port 22 is open in the EC2 security group

---

## Resolution Steps

### Cause A: Lint error in code
1. Run flake8 locally, fix all reported issues
2. Commit and push the fix:
   ```bash
   git add .
   git commit -m "fix: resolve flake8 lint errors"
   git push origin main
   ```

### Cause B: Failing test
1. Run pytest locally, read the assertion error
2. Fix either the code or the test (determine which is wrong)
3. Commit and push:
   ```bash
   git commit -m "fix: resolve failing test in test_app.py"
   git push origin main
   ```

### Cause C: EC2 instance stopped or IP changed
1. Start the instance if stopped — EC2 Console → Start
2. Note the new public IP
3. Update the GitHub Secret:
   - Settings → Secrets → EC2_HOST → update with new IP
4. Re-run the failed workflow:
   - Actions → failed run → Re-run failed jobs

### Cause D: SSH key secret corrupted or expired
1. Go to GitHub → Settings → Secrets → delete EC2_SSH_KEY
2. Re-add it with the correct contents of the .pem file:
   ```bash
   Get-Content "my-devops-key.pem"
   ```
3. Re-run the workflow

---

## Verification
- GitHub Actions workflow shows green checkmark on all three jobs
- Visit `http://<EC2_PUBLIC_IP>:5000` — latest code is live
- Check deploy timestamp:
  ```bash
  ssh ubuntu@<EC2_IP> "ls -la /home/ubuntu/flask-cicd-app/app.py"
  ```

---

## Escalation

| Condition | Escalate To | Contact Method |
|-----------|-------------|----------------|
| Tests pass locally but fail in pipeline consistently | Senior Engineer | Slack #ci-cd |
| GitHub Actions service itself is down | N/A — check status.github.com | Wait for GitHub |

---

## Prevention
- Run lint and tests locally before pushing (use pre-commit hooks)
- Use Elastic IP on EC2 to prevent IP changes on restart
- Store SSH key as a GitHub Secret — never hardcode in workflow file
- Add a ping/health check step before deploy to catch stopped instances early

---

## Revision History

| Date | Author | Change |
|------|--------|--------|
| 2026-06-21 | DevOps Team | Initial version |
