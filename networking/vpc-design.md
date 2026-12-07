# VPC Design

## What a VPC is

A Virtual Private Cloud is a logically isolated network inside an AWS Region. You choose the IP range, subnets, routing and gateways. Nothing enters or leaves the VPC unless a route, a gateway and a security rule allow it.

## Design

| Item | Value |
|---|---|
| Name | `secure-vpc` |
| IPv4 CIDR | `10.0.0.0/16` (65,536 addresses) |
| Tenancy | Default |
| DNS resolution | Enabled |
| DNS hostnames | Enabled (required for RDS endpoint names and SSM endpoints) |
| Regions / AZs | One region, two Availability Zones (a, b) |

### Why `10.0.0.0/16`

- Within RFC 1918 private space (`10.0.0.0/8`), so addresses are never routable on the internet.
- A /16 leaves room for many /24 subnets across tiers and AZs.
- **Plan for the future:** CIDRs of VPCs that will be peered, or connected through Transit Gateway or VPN, must not overlap. If other VPCs or on-premises networks use `10.0.0.0/16`, pick another range such as `10.20.0.0/16`.

### Address plan

| Range | Purpose |
|---|---|
| `10.0.1.0/24` – `10.0.2.0/24` | Public subnets |
| `10.0.11.0/24` – `10.0.12.0/24` | Private application subnets |
| `10.0.21.0/24` – `10.0.22.0/24` | Private database subnets |
| `10.0.31.0/24` onward | Reserved for growth (cache, endpoints, management) |

AWS reserves 5 addresses in each subnet (network, router, DNS, future use, broadcast), so a /24 gives 251 usable addresses.

## Design principles applied

1. **Segmentation by tier:** public edge, private application, private data.
2. **Least exposure:** only resources that must face the internet are in public subnets. No server accepts SSH.
3. **Defense in depth:** route tables (can it route?), security groups (is it allowed?), IAM (is the caller authorised?), encryption (is data protected?).
4. **High availability:** every tier spans two AZs.
5. **Private AWS service access:** S3 reached through a gateway endpoint, not the internet.

## Create (CLI)

```bash
export AWS_REGION=us-east-1
VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=secure-vpc}]' \
  --query Vpc.VpcId --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-support  '{"Value":true}'
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames '{"Value":true}'
```

## Verify

```bash
aws ec2 describe-vpcs --vpc-ids $VPC_ID --query 'Vpcs[0].[CidrBlock,State]'
aws ec2 describe-vpc-attribute --vpc-id $VPC_ID --attribute enableDnsHostnames
```

Console: **VPC → Your VPCs → Resource map** shows subnets, route tables and gateways in one view.
