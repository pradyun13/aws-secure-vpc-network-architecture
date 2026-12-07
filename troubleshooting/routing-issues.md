# Routing Troubleshooting

Routing determines **where** a packet is sent. A packet can be blocked by routing even when security groups are perfect.

## Rules to remember

1. The most specific route (longest prefix) wins; `local` always exists.
2. A subnet uses the route table it is **explicitly associated** with, otherwise the VPC's **main** route table.
3. Route tables are **per direction**: the return path needs a route too (for example peering).
4. A route whose target was deleted becomes **`blackhole`** and drops traffic.
5. A subnet is public only if its route table has `0.0.0.0/0 → igw`.

## Symptom guide

| Symptom | Likely routing cause | How to check | Fix |
|---|---|---|---|
| Private instance cannot reach the internet | Missing or blackholed `0.0.0.0/0 → nat` | `describe-route-tables`; look for `blackhole` | Recreate NAT; replace the route |
| NAT created but still no internet | NAT placed in a private subnet, or public RT lacks IGW route | Check the NAT's subnet route table | Recreate NAT in a public subnet |
| Instance "in a public subnet" is unreachable | Subnet is associated with the main table (no IGW route) | Subnet → Route table tab | Associate with `public-rt` |
| New subnet unexpectedly public | You added an IGW route to the **main** route table | Check main table | Remove it; use explicit tables |
| S3 uses NAT (cost spike) | Endpoint not associated with the route table | Look for the prefix-list route | Add the route table to the endpoint |
| S3 fails only in one AZ | Second private subnet uses a different route table without the endpoint | Compare tables | Associate both, or use one shared table |
| DB can reach the internet | DB subnets associated with a table that has a NAT route | `describe-route-tables` | Associate with `private-db-rt` (local only) |
| One AZ loses internet when another AZ fails | Single NAT in the failed AZ | Route targets | NAT per AZ with per-AZ route tables |
| Peered VPC unreachable | Missing route on **both** sides | Check each VPC's table for the peer CIDR | Add routes both ways |
| Overlapping CIDRs | Two networks use `10.0.0.0/16` | Compare CIDRs | Re-address; peering needs non-overlap |

## Diagnose commands

```bash
# Which route table is a subnet using?
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=$APP_A \
  --query 'RouteTables[0].[RouteTableId,Routes]'

# Is the subnet implicitly on the main table? (empty result above means yes)
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID Name=association.main,Values=true

# Any blackhole routes in the VPC?
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID \
  --query 'RouteTables[].Routes[?State==`blackhole`]'

# Prefix list behind the S3 route
aws ec2 describe-managed-prefix-lists --filters Name=prefix-list-name,Values=com.amazonaws.$AWS_REGION.s3
```

## Reachability Analyzer workflow

1. VPC → Reachability Analyzer → **Create and analyze path**.
2. Source: instance ENI. Destination: NAT Gateway, IGW, RDS ENI or the S3 endpoint. Protocol/port as needed.
3. Result **Reachable** shows the hop-by-hop path. **Not reachable** names the component (route table, SG, NACL) that blocks it.

Expected results for this project:

| Source → Destination | Expected |
|---|---|
| App EC2 → RDS :3306 | Reachable |
| App EC2 → Internet Gateway | Reachable (via NAT) |
| RDS → Internet Gateway | **Not reachable** (no route) |
| Internet Gateway → RDS | **Not reachable** |
| Internet Gateway → App EC2 | **Not reachable** |

## Worked example: "SSM stopped working after a change"

1. Symptom: instance `ConnectionLost` in SSM.
2. `describe-route-tables` for `private-app-rt` shows `0.0.0.0/0 → nat-0abc` with state `blackhole`.
3. Cause: the NAT Gateway was deleted during a cost cleanup.
4. Fix: create a new NAT in `public-a`, replace the route (`aws ec2 replace-route ...`), confirm `curl https://checkip.amazonaws.com`, SSM returns to `Online`.
5. Prevention: tag NAT/EIP, alarm on blackhole routes with AWS Config rule or EventBridge.
