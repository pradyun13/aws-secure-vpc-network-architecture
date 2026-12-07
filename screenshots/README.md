# Screenshots

Add real screenshots from **your** deployment. They prove the architecture was built, not just described.

| File | What to capture |
|---|---|
| `vpc-dashboard.png` | VPC → **Resource map** showing subnets, route tables, IGW, NAT and the endpoint |
| `subnet-configuration.png` | Subnet list with CIDRs, AZs and route table associations |
| `route-tables.png` | `private-app-rt` routes: local, S3 prefix list → vpce, `0.0.0.0/0` → NAT (and `private-db-rt` with local only) |
| `rds-configuration.png` | RDS instance details: **Publicly accessible: No**, subnet group, security group, encryption |
| `s3-endpoint.png` | Gateway endpoint details (service, state, associated route tables) |
| `ssm-session.png` | SSM session on the private EC2 running the `mysql` query and `aws s3 ls` |

Tips: blur account IDs, ARNs and public IPs; use PNG.
