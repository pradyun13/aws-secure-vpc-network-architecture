# NAT Gateway

## Purpose

Lets resources in **private subnets** start **outbound** connections to the internet (OS patches, package installs, SSM service endpoints, third-party APIs) while preventing the internet from starting connections **to** them.

## How it works

```
App EC2 (10.0.11.20)
   │  dest: 0.0.0.0/0  → route: nat-xxxx
   ▼
NAT Gateway (public-a, Elastic IP 3.x.x.x)
   │  source address rewritten to the Elastic IP; connection state tracked
   ▼
Internet Gateway → Internet
   ▲
   │  reply traffic matched to the tracked connection and returned to 10.0.11.20
```

Unsolicited inbound packets have no matching connection state and are dropped.

## Requirements

| Requirement | Detail |
|---|---|
| Subnet | Must be in a **public** subnet (route to IGW) |
| Address | An **Elastic IP** |
| Routing | Private route table has `0.0.0.0/0 → nat-xxxx` |
| Not needed by | The database subnets (no internet route by design) |

## Create

```bash
EIP_ALLOC=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id $PUB_A --allocation-id $EIP_ALLOC \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=secure-nat-a}]' \
  --query NatGateway.NatGatewayId --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_ID
aws ec2 create-route --route-table-id $APP_RT --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_ID
```

## Availability and cost trade-off

| Pattern | Pros | Cons |
|---|---|---|
| **1 NAT Gateway** (this project) | Cheapest | If AZ-a fails, AZ-b private subnets lose outbound access; cross-AZ data charges for AZ-b traffic |
| **1 NAT per AZ** | Resilient, no cross-AZ hop | Doubles the hourly charge |
| VPC endpoints instead of NAT | No NAT charge, more private | Per-endpoint hourly cost for interface endpoints; no general internet |

Production recommendation: NAT per AZ. Lab / portfolio: one NAT, then delete it when not in use.

## NAT Gateway vs NAT instance

| | NAT Gateway | NAT instance |
|---|---|---|
| Managed | Yes | You patch and scale it |
| Bandwidth | Scales up to 100 Gbps | Limited by instance type |
| Cost | Hourly + per GB processed | Instance cost |
| Security groups | Not applicable | Yes |

## Costs to watch

NAT Gateways bill **per hour plus per GB processed**, which often makes them the biggest line in a small AWS bill. The **S3 gateway endpoint removes S3 traffic from the NAT** (see `storage/s3-gateway-endpoint.md` and `cost-optimization/aws-cost-analysis.md`).

## Verify

```bash
# from the app server (through SSM)
curl -s https://checkip.amazonaws.com        # prints the NAT's Elastic IP
```

## Cleanup

Delete the NAT Gateway first, wait for `deleted`, then release the Elastic IP:

```bash
aws ec2 delete-nat-gateway --nat-gateway-id $NAT_ID
aws ec2 wait nat-gateway-deleted --nat-gateway-ids $NAT_ID
aws ec2 release-address --allocation-id $EIP_ALLOC
```
