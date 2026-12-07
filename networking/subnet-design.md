# Subnet Design

A subnet is a slice of the VPC CIDR that lives in **one** Availability Zone. Whether a subnet is "public" or "private" is not a setting. It is decided entirely by its **route table**: if the table has a route to an Internet Gateway, the subnet is public.

## Subnets

| Name | CIDR | AZ | Tier | Contains | Default route |
|---|---|---|---|---|---|
| `public-a` | 10.0.1.0/24 | us-east-1a | Public | NAT Gateway, (ALB / bastion if needed) | Internet Gateway |
| `public-b` | 10.0.2.0/24 | us-east-1b | Public | (ALB, second NAT for HA) | Internet Gateway |
| `private-app-a` | 10.0.11.0/24 | us-east-1a | Private | EC2 application server | NAT Gateway |
| `private-app-b` | 10.0.12.0/24 | us-east-1b | Private | EC2 (second app server) | NAT Gateway |
| `private-db-a` | 10.0.21.0/24 | us-east-1a | Private, isolated | RDS primary | **none** |
| `private-db-b` | 10.0.22.0/24 | us-east-1b | Private, isolated | RDS standby / subnet group member | **none** |

## Why three tiers

| Tier | Why it exists |
|---|---|
| Public | The only place with a path from the internet. Kept minimal. |
| Private app | Application servers need *outbound* internet (patches, SSM) but must not be reachable *inbound*. |
| Private DB | Databases need no internet at all. Without a default route, even a compromised database host cannot call out to the internet or exfiltrate over it. |

## Public IP behaviour

| Subnet | Auto-assign public IPv4 |
|---|---|
| Public | Optional. Only for resources that need it (NAT uses an Elastic IP). |
| Private | **Disabled** |

An instance in a public subnet is reachable from the internet only if it has a public/Elastic IP **and** the route table has an IGW route **and** its security group allows the traffic. All three are required.

## RDS requirement

An RDS DB subnet group needs subnets in **at least two AZs**, even for a single-AZ database. That is why two database subnets exist.

## Create (CLI)

```bash
mk() { aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block "$1" --availability-zone "$2" \
        --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$3}]" \
        --query Subnet.SubnetId --output text; }

PUB_A=$(mk 10.0.1.0/24  ${AWS_REGION}a public-a)
PUB_B=$(mk 10.0.2.0/24  ${AWS_REGION}b public-b)
APP_A=$(mk 10.0.11.0/24 ${AWS_REGION}a private-app-a)
APP_B=$(mk 10.0.12.0/24 ${AWS_REGION}b private-app-b)
DB_A=$(mk  10.0.21.0/24 ${AWS_REGION}a private-db-a)
DB_B=$(mk  10.0.22.0/24 ${AWS_REGION}b private-db-b)
```

## Network ACLs

The default NACL allows all traffic and is left as is. Security groups carry the access control. NACLs are stateless; if you tighten them, remember to allow ephemeral ports (1024-65535) for return traffic. A common hardening step is a DB-subnet NACL that only allows 3306 from the app subnets.
