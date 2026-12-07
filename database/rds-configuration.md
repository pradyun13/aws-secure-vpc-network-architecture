# RDS MySQL Configuration

## Settings

| Setting | Value | Reason |
|---|---|---|
| Engine | MySQL 8.0 | |
| Identifier | `secure-vpc-mysql` | |
| Instance class | `db.t3.micro` (lab) / `db.t3.medium`+ (prod) | |
| Storage | 20 GB gp3, storage autoscaling on | |
| Encryption at rest | **Enabled** (KMS) | Must be chosen at creation |
| VPC | `secure-vpc` | |
| DB subnet group | `secure-db-subnet-group` (`private-db-a`, `private-db-b`) | Needs ≥ 2 AZs |
| **Public access** | **No** | The core security decision |
| Security group | `db-sg` | 3306 from `app-sg` only |
| Master credentials | Managed in **Secrets Manager** (`--manage-master-user-password`) | No passwords in code |
| Backups | 7-day retention | Point-in-time recovery |
| Multi-AZ | Optional (recommended for prod) | Standby in the second AZ |
| Deletion protection | On for prod | |
| Auto minor version upgrade | On | |
| Log exports | error, slowquery | CloudWatch Logs |

## Create

```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name secure-db-subnet-group \
  --db-subnet-group-description "Private DB subnets" \
  --subnet-ids $DB_A $DB_B

aws rds create-db-instance \
  --db-instance-identifier secure-vpc-mysql \
  --engine mysql --engine-version 8.0 \
  --db-instance-class db.t3.micro \
  --allocated-storage 20 --storage-type gp3 --storage-encrypted \
  --master-username admin --manage-master-user-password \
  --db-subnet-group-name secure-db-subnet-group \
  --vpc-security-group-ids $DB_SG \
  --no-publicly-accessible \
  --backup-retention-period 7 \
  --enable-cloudwatch-logs-exports error slowquery \
  --no-multi-az
```

## What "not publicly accessible" really means

`PubliclyAccessible=false` makes the RDS endpoint DNS name resolve to the **private IP** inside the VPC and gives the instance no public IP. Even with a security group mistake, there is still no internet route to it, because the DB subnets have no IGW route.

## Why the database must not be exposed publicly

| Risk of a public RDS | How this design prevents it |
|---|---|
| Brute force and credential stuffing against port 3306 from the internet | No inbound path from the internet exists |
| Exploits against unpatched DB engines | Not reachable by scanners (Shodan etc.) |
| One misconfigured security group (`0.0.0.0/0`) exposes all data | Second layer: no IGW route in DB subnets; SG references `app-sg` rather than CIDRs |
| Data exfiltration after compromise | DB subnets have no outbound internet route |
| Compliance (PCI, HIPAA, SOC 2, ISO 27001) | Network segmentation is a standard control |
| Public DB convenience ("I need to query from my laptop") | Use SSM port forwarding instead (see `security/ssm-access.md`) |

The application server is the only component that needs the database, and it lives in the same VPC. **There is no business reason for the data tier to touch the internet.**

## Verify

```bash
aws rds describe-db-instances --db-instance-identifier secure-vpc-mysql \
  --query 'DBInstances[0].[DBInstanceStatus,PubliclyAccessible,StorageEncrypted,Endpoint.Address,DBSubnetGroup.VpcId]'
```

Expected: `available`, `false`, `true`, a `*.rds.amazonaws.com` name, your VPC ID.

## Operational notes

- Use a **custom parameter group** to enforce TLS (`require_secure_transport=ON`).
- Apply least-privilege **application DB users** (not `admin`) with grants limited to one schema.
- Test restore from snapshot periodically.
- Cleanup: take a final snapshot (or skip) and delete: `aws rds delete-db-instance --db-instance-identifier secure-vpc-mysql --skip-final-snapshot --delete-automated-backups`.
