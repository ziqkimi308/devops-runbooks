# Runbook: S3 Bucket Public Access Detected

**ID:** RB-003  
**Severity:** P1  
**Last Updated:** 2026-06-21  
**Owner:** DevOps Team  

---

## Overview
An S3 bucket's Block Public Access setting was disabled, potentially exposing
sensitive data to the internet. This is a P1 security incident — treat it as
a data breach until proven otherwise.

---

## Symptoms
- resource_report.py scheduled scan flags a bucket with 0.0.0.0/0 exposure
- CloudTrail shows PutBucketPublicAccessBlock API call with block=false
- Unexpected traffic spike on the bucket in CloudWatch S3 metrics

---

## Impact
- Potentially sensitive files accessible to anyone on the internet
- Compliance violation if regulated data is stored in the bucket
- Reputational damage if data is accessed maliciously

---

## Immediate Actions (First 5 Minutes)

1. Re-enable Block Public Access immediately — do not investigate first:
   ```bash
   aws s3api put-public-access-block \
     --bucket <BUCKET_NAME> \
     --public-access-block-configuration \
       "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
   ```
2. Verify the block is active:
   ```bash
   aws s3api get-public-access-block --bucket <BUCKET_NAME>
   ```
3. Assign ticket Priority 1 and notify Security/Engineering Lead immediately

---

## Investigation Steps

1. Check CloudTrail to identify who made the change:
   ```bash
   aws cloudtrail lookup-events \
     --lookup-attributes AttributeKey=ResourceName,AttributeValue=<BUCKET_NAME> \
     --start-time 2026-06-20T00:00:00Z \
     --query 'Events[*].{Time:EventTime,User:Username,Event:EventName}' \
     --output table
   ```

2. Check bucket policy for public statements:
   ```bash
   aws s3api get-bucket-policy --bucket <BUCKET_NAME>
   # Look for Principal: "*" which means anyone
   ```

3. Check bucket ACL:
   ```bash
   aws s3api get-bucket-acl --bucket <BUCKET_NAME>
   # Look for AllUsers or AuthenticatedUsers grantees
   ```

4. Check S3 server access logs for any access during the exposure window:
   - S3 → bucket → Properties → Server Access Logging → review logs

5. Identify what objects were in the bucket during the exposure:
   ```bash
   aws s3 ls s3://<BUCKET_NAME> --recursive
   ```

---

## Resolution Steps

### Cause A: Accidental misconfiguration by team member
1. Block Public Access already re-enabled in Immediate Actions
2. Remove any public bucket policy:
   ```bash
   aws s3api delete-bucket-policy --bucket <BUCKET_NAME>
   ```
3. Reset ACL to private:
   ```bash
   aws s3api put-bucket-acl --bucket <BUCKET_NAME> --acl private
   ```
4. Brief the team member on correct S3 configuration

### Cause B: Compromised credentials used to change setting
1. Identify the IAM user/role from CloudTrail
2. Immediately rotate or deactivate the credentials:
   ```bash
   aws iam update-access-key \
     --access-key-id <KEY_ID> \
     --status Inactive \
     --user-name <USERNAME>
   ```
3. Review all actions taken by those credentials in CloudTrail
4. Escalate to Security team for full credential compromise response

---

## Verification
- `get-public-access-block` returns all four settings as `true`
- Attempt to access a bucket object via public URL — should return 403 Forbidden
- No further unexpected CloudTrail events on the bucket

---

## Escalation

| Condition | Escalate To | Contact Method |
|-----------|-------------|----------------|
| Evidence of data access during exposure window | Security Lead | Phone immediately |
| Credentials confirmed compromised | Security Lead + Engineering Lead | Phone immediately |

---

## Prevention
- Enable AWS Config rule `s3-bucket-public-read-prohibited` to auto-detect violations
- Add S3 Block Public Access check to resource_report.py daily scan
- Use SCPs (Service Control Policies) to prevent disabling Block Public Access organisation-wide
- Enable MFA delete on sensitive buckets

---

## Revision History

| Date | Author | Change |
|------|--------|--------|
| 2026-06-21 | DevOps Team | Initial version |
