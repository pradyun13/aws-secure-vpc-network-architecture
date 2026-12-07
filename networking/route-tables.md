# Route Tables

A route table decides **where a packet leaves a subnet**. AWS picks the **most specific matching route** (longest prefix). The `local` route (VPC CIDR) always exists and cannot be removed, so every resource in the VPC can reach every other by default at the routing layer. Security groups then decide what is actually permitted.

## Tables

### `public-rt`: associated with `public-a`, `public-b`

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Traffic inside the VPC |
| `0.0.0.0/0` | `igw-xxxx` | Everything else goes to the internet directly |

### `private-app-rt`: associated with `private-app-a`, `private-app-b`

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | VPC traffic (reaches RDS) |
| `pl-xxxxxxxx` (S3 prefix list) | `vpce-xxxx` | **S3 via the gateway endpoint (most specific, wins over NAT)** |
| `0.0.0.0/0` | `nat-xxxx` | Other internet traffic exits through NAT |

### `private-db-rt`: associated with `private-db-a`, `private-db-b`

| Destination | Target | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Only VPC traffic. **No internet route at all** |

## How the S3 route wins

The gateway endpoint adds a route whose destination is a **managed prefix list** (`com.amazonaws.<region>.s3`), a set of S3's public CIDR blocks. A request to S3 matches that entry, which is more specific than `0.0.0.0/0`, so it goes to the endpoint and never reaches the NAT Gateway.

## Decision walk-through

| Source | Destination | Route chosen | Result |
|---|---|---|---|
| App server | RDS `10.0.21.15` | `10.0.0.0/16` local | Direct, private |
| App server | S3 | S3 prefix list → `vpce` | Private AWS backbone, no NAT charge |
| App server | `github.com` | `0.0.0.0/0` → NAT | Outbound via NAT + IGW |
| RDS | internet | no match | **Dropped (blackhole)**, by design |
| Internet | App server | n/a | No inbound path; NAT does not accept inbound connections |

## Create (CLI)

```bash
PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --query RouteTable.RouteTableId --output text)
APP_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --query RouteTable.RouteTableId --output text)
DB_RT=$(aws ec2 create-route-table  --vpc-id $VPC_ID --query RouteTable.RouteTableId --output text)

aws ec2 create-route --route-table-id $PUB_RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 create-route --route-table-id $APP_RT --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID

for S in $PUB_A $PUB_B; do aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $S; done
for S in $APP_A $APP_B; do aws ec2 associate-route-table --route-table-id $APP_RT --subnet-id $S; done
for S in $DB_A  $DB_B;  do aws ec2 associate-route-table --route-table-id $DB_RT  --subnet-id $S; done
```

The S3 route is added automatically when you create the gateway endpoint with `--route-table-ids $APP_RT` (see `storage/s3-gateway-endpoint.md`).

## Verify

```bash
aws ec2 describe-route-tables --route-table-ids $APP_RT --query 'RouteTables[0].Routes'
```

Look for `State: active` on every route. `blackhole` means the target (for example a deleted NAT Gateway) no longer exists.

## Best practices

- Use **separate route tables per tier**; never edit the VPC *main* route table to add an IGW route (new subnets would silently become public).
- Associate every subnet **explicitly**.
- If you run one NAT Gateway per AZ, create one private route table per AZ pointing to its local NAT.
