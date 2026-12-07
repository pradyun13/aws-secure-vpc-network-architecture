# Secure AWS VPC with Private Database & Storage

Secure AWS networking architecture with public/private subnet segmentation, private RDS MySQL, S3 Gateway VPC Endpoint and keyless EC2 administration using AWS Systems Manager.

> **Note:** Replace placeholders (`<ACCOUNT_ID>`, `<APP_BUCKET>`, resource IDs) with your own values, and make sure the docs reflect what you actually built.

![VPC Architecture](architecture/vpc-architecture.png)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture and Network Design](#2-architecture-and-network-design)
3. [Component Reference](#3-component-reference)
4. [Practical Networking Demonstration](#4-practical-networking-demonstration)
5. [Why RDS Is Not Public](#5-why-rds-is-not-public)
6. [Security Model](#6-security-model)
7. [Build Order](#7-build-order)
8. [Verification Checklist](#8-verification-checklist)
9. [Troubleshooting](#9-troubleshooting)
10. [Cost](#10-cost)
11. [Cleanup](#11-cleanup)
12. [Interview Talking Points](#12-interview-talking-points)

---

## 1. Project Overview

**Goal:** build a VPC where the application and data tiers have **no inbound internet exposure**, yet still receive patches, reach S3 privately and are administered without SSH keys.

| Requirement | Solution |
|---|---|
| Isolate resources by trust level | Public, private-app and private-DB subnets in two AZs |
| Keep the database off the internet | RDS MySQL in isolated subnets, `PubliclyAccessible=false`, SG allows only the app tier |
| Let private servers fetch updates | NAT Gateway (outbound only) |
| Reach S3 without internet or NAT | S3 **Gateway VPC Endpoint** (free, private) |
| Administer servers without SSH | **AWS Systems Manager Session Manager** (IAM-authenticated, no port 22, no keys) |

---

## 2. Architecture and Network Design

| Tier | CIDR | Route table | Contents |
|---|---|---|---|
| VPC | `10.0.0.0/16` | | |
| Public `a` / `b` | `10.0.1.0/24` / `10.0.2.0/24` | `0.0.0.0/0 → IGW` | NAT Gateway |
| Private app `a` / `b` | `10.0.11.0/24` / `10.0.12.0/24` | `0.0.0.0/0 → NAT`, S3 prefix list `→ vpce` | EC2 application server |
| Private DB `a` / `b` | `10.0.21.0/24` / `10.0.22.0/24` | `local` only | RDS MySQL |

![Traffic flow](architecture/traffic-flow.png)

> If your build differs (for example a single database subnet tier shared with the app tier, or no NAT), update the table and diagrams to match the real implementation.

---

## 3. Component Reference

| Topic | What it explains | Doc |
|---|---|---|
| **VPC** | CIDR `10.0.0.0/16`, address plan, DNS settings | [`networking/vpc-design.md`](networking/vpc-design.md) |
| **Public subnet** | Internet-facing resources; "public" is defined by the route table | [`networking/subnet-design.md`](networking/subnet-design.md) |
| **Private subnet** | Internal app and database resources | [`networking/subnet-design.md`](networking/subnet-design.md) |
| **Internet Gateway** | Internet connectivity for public subnets, 1:1 NAT | [`networking/internet-gateway.md`](networking/internet-gateway.md) |
| **NAT Gateway** | Outbound-only internet for private resources; HA vs cost | [`networking/nat-gateway.md`](networking/nat-gateway.md) |
| **Route tables** | Most-specific route wins; how S3 bypasses NAT | [`networking/route-tables.md`](networking/route-tables.md) |
| **Security groups** | Stateful rules, SG-to-SG references | [`security/security-groups.md`](security/security-groups.md) |
| **IAM roles** | Instance profile, least privilege, IMDSv2 | [`security/iam-roles.md`](security/iam-roles.md) |
| **SSM** | Keyless access, port-forwarding to RDS | [`security/ssm-access.md`](security/ssm-access.md) |
| **RDS MySQL** | Private database configuration | [`database/rds-configuration.md`](database/rds-configuration.md) |
| **DB connectivity** | Step-by-step proof, positive and negative tests | [`database/database-connectivity.md`](database/database-connectivity.md) |
| **S3 Gateway Endpoint** | Private S3 path, endpoint and bucket policies | [`storage/s3-gateway-endpoint.md`](storage/s3-gateway-endpoint.md) |

---

## 4. Practical Networking Demonstration

```
EC2 Application Server (private-app subnet)
         │
         ├────────────▶ RDS MySQL
         │              TCP 3306
         │              Private access: local route + db-sg allows app-sg
         │
         └────────────▶ S3
                        Gateway Endpoint
                        Private routing: S3 prefix list → vpce
```

### Step by step (run inside an SSM session, no SSH)

```bash
# Connect without keys or open ports
aws ssm start-session --target <instance-id>

# 1. RDS: private DNS, TCP reachability, query
nslookup <rds-endpoint>                  # resolves to 10.0.21.x / 10.0.22.x
nc -zv <rds-endpoint> 3306               # succeeded
mysql -h <rds-endpoint> -u <user> -p --ssl-mode=REQUIRED -e "SELECT NOW();"

# 2. S3 through the gateway endpoint
aws s3 cp test.txt s3://<APP_BUCKET>/test.txt
aws s3 ls s3://<APP_BUCKET>/

# 3. Show the route that carried it
aws ec2 describe-route-tables --route-table-ids <private-app-rt> \
  --query 'RouteTables[0].Routes'
```

What each result proves:

| Test | Proves |
|---|---|
| RDS resolves to a `10.x` address and the query works | The database is reachable **privately** inside the VPC |
| `mysql` from a laptop times out | The database is **not** reachable from outside |
| S3 works, and the route table shows `pl-… → vpce-…` | S3 traffic uses the **endpoint** |
| S3 still works with the NAT route removed temporarily | S3 does **not depend on NAT/internet** |
| `curl https://example.com` from the app server works only with the NAT route | NAT provides **outbound-only** internet |
| Reachability Analyzer: IGW → RDS = not reachable | **Verified isolation** |

---

## 5. Why RDS Is Not Public

A database holds the most valuable data in the system, and it has **no reason to talk to the internet**. Only the application server connects to it, and that server is inside the same VPC.

| If RDS were public | In this design |
|---|---|
| Port 3306 is exposed to brute force and exploit scanning | No inbound path exists |
| One wrong security group rule (`0.0.0.0/0`) leaks everything | Second layer: DB subnets have no IGW route; SG references `app-sg`, not CIDRs |
| A compromised database host could exfiltrate data outbound | No default route, so no outbound internet |
| Fails common compliance expectations (PCI, HIPAA, SOC 2) | Segmentation is a standard control |
| Developers connect from laptops, bypassing controls | They use **SSM port forwarding**, which is IAM-authenticated and logged in CloudTrail |

This is **defense in depth**: no public IP → no route → security group → TLS → database user permissions → encryption at rest.

---

## 6. Security Model

| Layer | Control |
|---|---|
| Network | Three-tier subnets, no IGW route for app and DB subnets, no inbound at all to app servers |
| Host firewall | Security groups chained by reference (`db-sg` ← `app-sg`) |
| Identity | IAM instance profile; no access keys on servers; least-privilege S3 and Secrets Manager access |
| Administration | SSM Session Manager: no SSH, no keys, no bastion; IMDSv2 required |
| Data in transit | TLS to RDS; HTTPS to S3 (`aws:SecureTransport`) |
| Data at rest | RDS storage encryption (KMS); S3 default encryption; EBS encryption |
| S3 | Block Public Access, endpoint policy, bucket policy with `aws:sourceVpce` |
| Credentials | RDS master password managed in Secrets Manager |
| Visibility | CloudTrail (SSM sessions), VPC Flow Logs, RDS logs to CloudWatch |

---

## 7. Build Order

1. VPC, DNS settings → [`vpc-design.md`](networking/vpc-design.md)
2. Six subnets → [`subnet-design.md`](networking/subnet-design.md)
3. Internet Gateway → [`internet-gateway.md`](networking/internet-gateway.md)
4. NAT Gateway + Elastic IP → [`nat-gateway.md`](networking/nat-gateway.md)
5. Route tables and associations → [`route-tables.md`](networking/route-tables.md)
6. Security groups → [`security-groups.md`](security/security-groups.md)
7. IAM role / instance profile → [`iam-roles.md`](security/iam-roles.md)
8. S3 bucket + Gateway Endpoint → [`s3-gateway-endpoint.md`](storage/s3-gateway-endpoint.md)
9. RDS subnet group + MySQL instance → [`rds-configuration.md`](database/rds-configuration.md)
10. EC2 app server (no key pair) and SSM session → [`ssm-access.md`](security/ssm-access.md)
11. Run the demonstration → [`database-connectivity.md`](database/database-connectivity.md)

---

## 8. Verification Checklist

- [ ] `public-rt` has `0.0.0.0/0 → igw`; private tables do not
- [ ] `private-app-rt` has `0.0.0.0/0 → nat` and an S3 prefix-list route to `vpce`
- [ ] `private-db-rt` has **only** `local`
- [ ] RDS: Publicly accessible = **No**; encrypted; in DB subnet group
- [ ] `db-sg` inbound 3306 source = `app-sg`
- [ ] `app-sg` has **no inbound rules**; instance has **no key pair**
- [ ] SSM session works; `PingStatus = Online`
- [ ] `aws s3 ls` works from EC2; `mysql` query works from EC2
- [ ] MySQL connection from outside the VPC fails
- [ ] Reachability Analyzer confirms IGW → RDS is not reachable

---

## 9. Troubleshooting

| Area | Doc |
|---|---|
| EC2 ↔ RDS, SSM, internet, S3 connectivity | [`troubleshooting/connectivity-issues.md`](troubleshooting/connectivity-issues.md) |
| Route tables, NAT blackholes, endpoint association, CIDR overlap | [`troubleshooting/routing-issues.md`](troubleshooting/routing-issues.md) |

Rule of thumb: **routing** (can it get there?) → **security group / NACL** (is it allowed?) → **service** (is it listening?) → **credentials**.

---

## 10. Cost

Full breakdown: [`cost-optimization/aws-cost-analysis.md`](cost-optimization/aws-cost-analysis.md)

| Item | Approx. monthly (us-east-1) |
|---|---|
| NAT Gateway | ~$33 + data, **the largest cost** |
| RDS `db.t3.micro` + storage | ~$15 |
| EC2 `t3.micro` | ~$8 |
| S3 Gateway Endpoint, SSM, VPC, IGW, SGs | **$0** |

The security features (private RDS, S3 endpoint, SSM) add almost no cost. Delete the NAT and RDS when not demonstrating.

---

## 11. Cleanup

1. Terminate the EC2 instance
2. Delete the RDS instance (and snapshots you don't need)
3. Delete the NAT Gateway, wait for `deleted`, then **release the Elastic IP**
4. Delete the VPC endpoint
5. Empty and delete the S3 bucket
6. Detach and delete the Internet Gateway
7. Delete subnets, then custom route tables, then security groups (`db-sg` before `app-sg` if they reference each other)
8. Delete the VPC
9. Delete IAM role / instance profile and the Secrets Manager secret
10. Check **Cost Explorer** and the **Elastic IPs** page the next day

---

## 12. Interview Talking Points

- **"What makes a subnet public?"** Its route table has a route to an Internet Gateway; nothing else. A public IP and a permissive security group are also needed for reachability.
- **"NAT Gateway vs IGW?"** The IGW is a two-way path for resources with public IPs. The NAT lets private resources initiate outbound connections only.
- **"Why did S3 not go through the NAT?"** The endpoint's S3 prefix-list route is more specific than `0.0.0.0/0`, so it wins (longest-prefix match). It is also free.
- **"How do you secure RDS?"** No public IP, isolated subnets with no internet route, SG-to-SG rule on 3306, TLS, encryption at rest, secrets in Secrets Manager, least-privilege DB users.
- **"How do you access a private DB for debugging?"** SSM port forwarding through the app server; no bastion, no open ports, fully audited.
- **"Security group vs NACL?"** Stateful, instance-level, allow-only vs stateless, subnet-level, allow and deny.
- **"What would you change for production?"** NAT per AZ, Multi-AZ RDS, ALB + WAF in public subnets, VPC Flow Logs, SSM interface endpoints, IaC (Terraform/CloudFormation).

## License

MIT
