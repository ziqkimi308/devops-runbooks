# DevOps Runbooks

Operational runbooks for common DevOps incidents.

## Runbooks

| ID | Title | Severity | Queue |
|----|-------|----------|-------|
| [RB-001](docs/runbooks/RB-001-high-cpu-ec2.md) | EC2 High CPU Utilisation | P2 | Monitoring |
| [RB-002](docs/runbooks/RB-002-pipeline-failure.md) | GitHub Actions Pipeline Failure | P2 | CI-CD |
| [RB-003](docs/runbooks/RB-003-s3-public-access.md) | S3 Bucket Public Access Detected | P1 | Security |
| [RB-004](docs/runbooks/RB-004-k8s-crashloopbackoff.md) | Kubernetes Pod CrashLoopBackOff | P2 | Infrastructure |
| [RB-005](docs/runbooks/RB-005-disk-space-critical.md) | Disk Space Critical on EC2 | P2 | Scripting-Automation |

## Template
Use [TEMPLATE.md](docs/runbooks/TEMPLATE.md) when writing new runbooks.

## Structure
- Each runbook covers: Overview, Symptoms, Impact, Immediate Actions,
  Investigation, Resolution, Verification, Escalation, Prevention
- Severity: P1 (critical), P2 (high), P3 (medium)