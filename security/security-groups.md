# Security Groups

Security groups are **stateful, instance-level firewalls**: allow rules only (no deny), and return traffic is automatically permitted. They evaluate **all** rules and permit traffic if any rule matches.

## Principle: reference groups, not IP ranges

Instead of "allow 10.0.11.0/24", the database rule says "allow members of `app-sg`". This stays correct when IPs change, instances scale, or subnets are renumbered, and it works as an identity check at the network layer.

## Groups

### `app-sg`: application EC2

| Direction | Protocol / Port | Source / Destination | Why |
|---|---|---|---|
| Inbound | none | n/a | No SSH, no public listener. Admin access is through SSM |
| Outbound | TCP 3306 | `db-sg` | Query MySQL |
| Outbound | TCP 443 | `0.0.0.0/0` | SSM, package repos, S3 (traffic uses the endpoint for S3 and NAT for the rest) |

*(If your app serves web traffic, add inbound 80/443 from an ALB security group, never from the internet.)*

### `db-sg`: RDS MySQL

| Direction | Protocol / Port | Source / Destination | Why |
|---|---|---|---|
| Inbound | TCP 3306 | **`app-sg`** | Only the application tier |
| Outbound | none required | n/a | RDS initiates no outbound connections |

### (Optional) `alb-sg`

| Inbound | TCP 443 from `0.0.0.0/0` |
|---|---|
| Outbound | TCP app-port to `app-sg` |

## Create (CLI)

```bash
APP_SG=$(aws ec2 create-security-group --group-name app-sg --description "App servers" --vpc-id $VPC_ID --query GroupId --output text)
DB_SG=$(aws ec2 create-security-group  --group-name db-sg  --description "RDS MySQL"   --vpc-id $VPC_ID --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $DB_SG --protocol tcp --port 3306 --source-group $APP_SG

# Tighten app-sg egress (default allows all). Remove the default rule, then add specific ones.
aws ec2 revoke-security-group-egress --group-id $APP_SG --ip-permissions 'IpProtocol=-1,IpRanges=[{CidrIp=0.0.0.0/0}]'
aws ec2 authorize-security-group-egress --group-id $APP_SG --ip-permissions "IpProtocol=tcp,FromPort=3306,ToPort=3306,UserIdGroupPairs=[{GroupId=$DB_SG}]"
aws ec2 authorize-security-group-egress --group-id $APP_SG --ip-permissions 'IpProtocol=tcp,FromPort=443,ToPort=443,IpRanges=[{CidrIp=0.0.0.0/0}]'
```

## Security group vs NACL

| | Security group | Network ACL |
|---|---|---|
| Level | Instance / ENI | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and deny |
| Evaluation | All rules | Numbered order |
| This project | Primary control | Default (allow all) |

## Layers protecting the database

1. No public IP and `PubliclyAccessible=false`
2. DB subnets have **no route** to an internet gateway or NAT
3. `db-sg` allows only `app-sg` on 3306
4. TLS in transit, encryption at rest
5. Database users with least privilege; credentials in Secrets Manager

## Audit

```bash
aws ec2 describe-security-groups --group-ids $DB_SG --query 'SecurityGroups[0].IpPermissions'
```

Check that no rule shows `0.0.0.0/0` on a database or SSH port. Use **VPC Reachability Analyzer** to prove (and document) that the internet cannot reach the DB.
