# AWS Cost Analysis

Approximate **us-east-1, on-demand** prices at the time of writing. They change; always confirm in the [AWS Pricing Calculator](https://calculator.aws/) and the service pricing pages.

## Monthly estimate (lab sizing, ~730 hours)

| Component | Basis | Approx. cost |
|---|---|---|
| VPC, subnets, route tables, security groups, IGW | Free | $0 |
| **NAT Gateway** (1) | ~$0.045/hour + ~$0.045/GB processed | **~$33 + data** |
| Elastic IP on NAT | Public IPv4 ~$0.005/hour | ~$3.65 |
| EC2 `t3.micro` (1) | ~$0.0104/hour | ~$7.6 |
| EBS gp3 8 GB | ~$0.08/GB-month | ~$0.64 |
| **RDS MySQL `db.t3.micro`** single-AZ | ~$0.017/hour | ~$12.4 |
| RDS storage gp3 20 GB | ~$0.115/GB-month | ~$2.3 |
| RDS backup storage | Free up to the DB size | $0 |
| **S3 Gateway Endpoint** | **Free** | **$0** |
| S3 storage / requests | Pay per use | pennies |
| SSM Session Manager | Free | $0 |
| CloudWatch Logs / Secrets Manager | Small | ~$0.40/secret |
| **Total (approx.)** | | **~$60 / month if left running** |

Free-tier eligibility (EC2 and RDS micro hours for new accounts) can offset the compute and database lines, but **not the NAT Gateway**.

## What drives the bill

1. **NAT Gateway** is the largest line item, billed hourly even when idle.
2. RDS runs 24/7.
3. Public IPv4 addresses (EIPs, ALB nodes) are billed hourly.
4. Cross-AZ data transfer (for example an AZ-b instance using the NAT in AZ-a).

## Optimisation levers

| Action | Saving | Trade-off |
|---|---|---|
| **S3 Gateway Endpoint** (already used) | Removes S3 traffic from NAT data-processing charges (large for heavy S3 use) | None; it is free |
| **Delete the NAT when not demoing** | ~$33/month | Private instances lose general internet; SSM stops unless interface endpoints exist |
| Replace NAT with SSM **interface endpoints** (`ssm`, `ssmmessages`, `ec2messages`) | Roughly $0.01/hour per endpoint per AZ (3 endpoints × 1 AZ ≈ $22). Cheaper only if you need no other internet access or NAT would be 2+ AZs | More private, more endpoints to manage |
| Single NAT instead of one per AZ (non-prod) | Halves NAT hourly cost | Less resilient, cross-AZ charges |
| **Stop RDS** when not used | Compute billing pauses | Auto-restarts after 7 days; storage still billed |
| Smaller instance classes / Graviton (`t4g`) | ~10-20% | Compatibility |
| Savings Plans / Reserved Instances (RDS, EC2) | Up to ~30-60% | 1-3 year commitment |
| S3 lifecycle rules (IA, Glacier, expire) | Storage cost | Retrieval fees |
| Delete unattached EBS volumes, old snapshots, unused Elastic IPs | Small but constant | |
| Budgets + alerts | Prevents surprises | |

## Guardrails

```bash
# Alert at $20 actual spend (create via console: Billing → Budgets) or CLI with a budget JSON
aws budgets create-budget --account-id <ACCOUNT_ID> --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json
```

- Enable **Cost Anomaly Detection**.
- Tag everything (`Project=secure-vpc`) and activate cost allocation tags to see the project's real spend in Cost Explorer.

## Lab workflow to keep cost low

1. Build the stack, capture screenshots, run the demonstrations.
2. Tear down in this order: EC2 → RDS → NAT Gateway (wait) → release EIP → VPC endpoint → IGW → subnets → route tables → security groups → VPC.
3. Next day, check Cost Explorer and the **Elastic IPs** page for leftovers.

## Interview talking point

"The security design (private RDS, S3 endpoint, SSM) adds almost no cost. The significant cost is the NAT Gateway, so I scoped it to private-app subnets only, moved S3 traffic onto a free gateway endpoint, and documented when to swap it for interface endpoints or one NAT per AZ."
