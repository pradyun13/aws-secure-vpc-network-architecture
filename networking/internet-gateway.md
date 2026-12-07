# Internet Gateway (IGW)

## What it does

A horizontally scaled, highly available, **free** VPC component that does two things:

1. Provides a **target in route tables** for internet-bound traffic.
2. Performs **one-to-one NAT** between an instance's private IP and its public/Elastic IPv4 address.

It has no bandwidth limit and no single point of failure, and AWS does not charge for it (public IPv4 addresses are charged separately).

## What makes a subnet "public"

All of these must be true for a resource to be reachable from the internet:

| Requirement | In this project |
|---|---|
| Subnet route table has `0.0.0.0/0 → igw` | `public-rt` |
| Resource has a public or Elastic IPv4 | NAT Gateway (Elastic IP) |
| Security group allows the inbound traffic | n/a (no public instance) |
| NACL allows it | Default NACL |

Private subnets lack the IGW route, so even if someone attached a public IP to an instance there, it still would not be reachable.

## Setup

```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=secure-igw}]' \
  --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 create-route --route-table-id $PUB_RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
```

One IGW per VPC.

## Verify

```bash
aws ec2 describe-internet-gateways --internet-gateway-ids $IGW_ID --query 'InternetGateways[0].Attachments'
```

## Role in this architecture

The IGW is the exit path for the **NAT Gateway** (which sits in a public subnet). Private instances never talk to the IGW directly. They go through the NAT, which has the public address.

## Cleanup note

Detach before delete: `aws ec2 detach-internet-gateway ...`. Detaching fails while any Elastic IP or NAT Gateway in the VPC is still mapped.
