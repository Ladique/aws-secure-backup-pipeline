# Secure Automated Backup & Audit Pipeline on AWS

An end-to-end, production-grade cloud architecture demonstrating secure, automated, write-once-read-many (WORM) compliant backups for an isolated private application server, backed by an event-driven serverless audit logging pipeline and FinOps cost controls on AWS (`us-east-1`).

---

## Table of Contents
- [Project Overview](#project-overview)
- [Architecture & System Design](#architecture--system-design)
- [AWS Services & Responsibilities](#aws-services--responsibilities)
- [Step-by-Step Implementation Walkthrough](#step-by-step-implementation-walkthrough)
  - [Step 1: Custom VPC & S3 Gateway Endpoint](#step-1-custom-vpc--s3-gateway-endpoint)
  - [Step 2: Bastion Host & Private App Server Hardening](#step-2-bastion-host--private-app-server-hardening)
  - [Step 3: IAM Least-Privilege & Write-Only Enforcement](#step-3-iam-least-privilege--write-only-enforcement)
  - [Step 4: Systemd Log Generator & Automated Cron Backups](#step-4-systemd-log-generator--automated-cron-backups)
  - [Step 5: Event-Driven Serverless Audit Pipeline (Lambda & DynamoDB)](#step-5-event-driven-serverless-audit-pipeline-lambda--dynamodb)
- [Security & FinOps Highlights](#security--finops-highlights)
- [Verification & Test Evidence](#verification--test-evidence)
- [Cost Management & Cleanup](#cost-management--cleanup)
- [Repository Structure](#repository-structure)

---

## Project Overview

In production cloud environments, application workloads continuously generate operational logs and transactional state. A critical security vulnerability occurs when application servers hold `s3:DeleteObject` or overwrite permissions on their backup buckets—if the server is compromised by ransomware or an attacker, historical backups can be permanently destroyed.

### Key Engineering Objectives
* **Zero Internet Exposure:** The application server (`pipeline-appserver`) resides in an isolated private subnet (`10.0.2.0/24`) with no public IP and zero outbound internet access.
* **Private AWS Backbone Routing:** After initial package setup, the temporary NAT Gateway was deleted; backups traverse the private AWS network exclusively via an **S3 Gateway VPC Endpoint**.
* **Tamper-Resistant Write-Only Backups:** The app server's IAM role (`AppServerBackupRole`) strictly permits `s3:PutObject` into `backups/*` while explicitly denying `s3:DeleteObject`.
* **Automated Daemon & Scheduled Archiving:** A `systemd` service generates continuous application telemetry every 30 seconds, while a `cron` job archives and uploads compressed `.tar.gz` snapshots every 10 minutes.
* **Zero-Touch Serverless Audit Trail:** S3 `ObjectCreated:Put` events automatically trigger an AWS Lambda function (`backup-audit`) to write immutable metadata records into Amazon DynamoDB (`pipeline-backup-log`).

---

## Architecture & System Design

![Secure Automated Backup Pipeline Architecture](architecture/architecture.png.webp)

```mermaid
flowchart LR
    Admin["Admin (/32 IP)"] -->|SSH :22| IGW["Internet Gateway"]
    IGW --> Bastion["Bastion Host<br/>(Public Subnet 10.0.1.0/24)"]
    Bastion -->|SSH :22| App["Private App Server<br/>(Private Subnet 10.0.2.0/24)<br/>No Public IP / No Internet"]
    App -->|s3:PutObject only| VPCE["S3 Gateway<br/>VPC Endpoint"]
    VPCE -->|Private AWS Network| S3[("Amazon S3<br/>latunde-backup-pipeline/backups/")]
    S3 -->|s3:ObjectCreated:Put| Lambda["AWS Lambda<br/>(backup-audit)"]
    Lambda -->|dynamodb:PutItem| DDB[("Amazon DynamoDB<br/>(pipeline-backup-log)")]
    Lambda --> CW["Amazon CloudWatch Logs"]
```

---

## AWS Services & Responsibilities

| Service | Resource Name / ID | Security & Functional Role |
| :--- | :--- | :--- |
| **Amazon VPC** | `pipeline-vpc` (`vpc-0abcbe399d1310fbd`) | Custom `10.0.0.0/16` network isolating public ingress from private compute. |
| **VPC Endpoint** | `pipeline-s3-endpoint` (`vpce-0d8abccfdf83f856b`) | Routes S3 traffic privately without requiring an ongoing NAT Gateway. |
| **Amazon EC2** | `pipeline-bastion-host` (`i-0e342a8587b4a87c8`) | `t2.micro` jump host in `us-east-1a` (`10.0.1.131`) accepting SSH strictly from admin IP. |
| **Amazon EC2** | `pipeline-appserver` (`i-04913bb55b7ed7bc0`) | `t2.micro` Ubuntu 24.04 server in `us-east-1b` (`10.0.2.89`) with no public IP. |
| **Amazon S3** | `latunde-backup-pipeline` | Private object store housing timestamped `.tar.gz` archives under `backups/`. |
| **AWS IAM** | `AppServerBackupRole` & `BackupAudit` | Enforces strict least-privilege permissions (`s3:PutObject` and `dynamodb:PutItem`). |
| **AWS Lambda** | `backup-audit` (Python 3.13) | Event-driven function triggered on S3 PUT events to extract backup metadata. |
| **Amazon DynamoDB** | `pipeline-backup-log` | NoSQL audit table storing `pipeline-backup-key`, `bucket`, `size_bytes`, and `uploaded_at`. |
| **AWS Budgets** | `pipeline-budget` ($4.00/mo) | FinOps cost guardrails monitoring spend in real time. |

---

## Step-by-Step Implementation Walkthrough

### Step 1: Custom VPC & S3 Gateway Endpoint
A dual-tier VPC (`pipeline-vpc`, `10.0.0.0/16`) was provisioned in `us-east-1` with a public subnet (`pipeline-public-subnet`, `10.0.1.0/24`) and a private subnet (`pipeline-private-subnet`, `10.0.2.0/24`). After bootstrapping the private instance, the temporary NAT Gateway was deleted and replaced with an **S3 Gateway VPC Endpoint** (`vpce-0d8abccfdf83f856b`) in `pipeline-private-rt` to eliminate ongoing NAT hourly costs while maintaining private S3 connectivity.

![VPC Resource Map](screenshots/04a-vpc-resource-map.png.png)
![Private Route Table with S3 Gateway Endpoint](screenshots/01a-private-route-table.png.png)

---

### Step 2: Bastion Host & Private App Server Hardening
* **Bastion Security Group (`pipeline-bastion-sg` / `sg-053d82efeb4e3908a`):** Restricts inbound TCP port `22` strictly to a single administrator `/32` CIDR block.
* **App Server Security Group (`pipeline-appserver-sg` / `sg-0eb73a94cebc4cc4b`):** Blocks all public ingress and accepts SSH exclusively from `sg-053d82efeb4e3908a`.

![Bastion Security Group](screenshots/02b-bastion-sg.png.png)
![Private App Server Security Group](screenshots/02a-appserver-sg.png.png)
![EC2 Instances and IAM Role Attachment](screenshots/07-ec2-instances-role.png.png)
![SSH Agent Forwarding Jump to Private App Server](screenshots/03b-ssh-private-server.png.png)

---

### Step 3: IAM Least-Privilege & Write-Only Enforcement
The customer-managed policy `AppServer-Backup-WriteOnly` was attached to `AppServerBackupRole`. It grants `s3:PutObject` exclusively to the `backups/*` prefix and omits `s3:DeleteObject`, `s3:GetObject`, and `s3:ListBucket`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::latunde-backup-pipeline/backups/*"
    }
  ]
}
```

![IAM Write-Only Policy](screenshots/08a-iam-appserver-role.png.png)

#### Write-Only & Immutability Verification
Testing directly from `pipeline-appserver` (`10.0.2.89`) confirmed:
1. Uploading outside the `backups/*` prefix fails with `AccessDenied`.
2. Uploading to `s3://latunde-backup-pipeline/backups/exam.txt` succeeds.
3. Attempting to delete the uploaded file (`aws s3 rm`) fails with explicit `AccessDenied`.

![IAM Immutability Test](screenshots/05a-s3-immutability-test.png.png)

---

### Step 4: Systemd Log Generator & Automated Cron Backups
1. **Continuous Telemetry Daemon:** `/home/ubuntu/data-generator.sh` runs as an enabled `systemd` service (`data-generator.service`), appending ISO-8601 timestamps to `/var/app/data/app.log` every 30 seconds with automatic restart resilience.
2. **Automated Cron Archiving:** `/home/ubuntu/backup.sh` compresses `/var/app/data` into `/tmp/backup-YYYY-MM-DD-HHMM.tar.gz`, uploads it to S3 via `/usr/local/bin/aws`, logs the result to `/var/log/backup.log`, and cleans up `/tmp`. Scheduled in root's crontab (`*/10 * * * *`).

```bash
#!/bin/bash
set -euo pipefail

TIMESTAMP=$(date +%Y-%m-%d-%H%M)
ARCHIVE="/tmp/backup-${TIMESTAMP}.tar.gz"
BUCKET="s3://latunde-backup-pipeline/backups/"

# Compress the folder
tar -czf "${ARCHIVE}" -C /var/app data

# Upload to S3
if /usr/local/bin/aws s3 cp "${ARCHIVE}" "${BUCKET}"; then
    echo "[$(date)] SUCCESS: Uploaded backup-${TIMESTAMP}.tar.gz" >> /var/log/backup.log
    rm "${ARCHIVE}"
else
    echo "[$(date)] FAILURE: Failed to upload backup-${TIMESTAMP}.tar.gz" >> /var/log/backup.log
    exit 1
fi
```

![Systemd Data Generator Status](screenshots/13-systemd-service-status.png.png)
![Application Log Output](screenshots/09-app-log-output.png.png)
![Backup Script Implementation](screenshots/12-backup-script.png.png)

#### Offline Isolation & S3 Endpoint Proof
Running `curl -m 5 https://example.com` timed out—proving the private server has **zero public internet access**—while `sudo /home/ubuntu/backup.sh` immediately succeeded via the S3 Gateway Endpoint:

![Zero Internet Isolation and S3 Upload Verification](screenshots/19-zero-internet-s3-test.png.png)

---

### Step 5: Event-Driven Serverless Audit Pipeline (Lambda & DynamoDB)
Every `s3:ObjectCreated:Put` event under `backups/` invokes the `backup-audit` Lambda function (`BackupAudit` execution role). Using `Lambda-DynamoDB-Audit-Policy`, Lambda is strictly scoped to `dynamodb:PutItem` on `arn:aws:dynamodb:us-east-1:110156539033:table/pipeline-backup-log`, recording the object key (`pipeline-backup-key`), `bucket`, `size_bytes`, and `uploaded_at` timestamp.

![DynamoDB Audit Table Records](screenshots/15-dynamodb-audit-items.png.png)
![Lambda S3 Trigger Configuration](screenshots/06-lambda-s3-trigger.png.png)
![Lambda Least-Privilege IAM Policy](screenshots/16a-lambda-role-document.png.png)
![CloudWatch Lambda Execution Logs](14-cloudwatch-lambda-logs.png.png)

---

## Security & FinOps Highlights

