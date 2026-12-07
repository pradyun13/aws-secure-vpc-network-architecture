# Connectivity Troubleshooting

Method: confirm the **path**, then the **permission**, then the **service**. Work from the source outward.

```
DNS resolves? → Route exists? → Security group allows? → NACL allows? → Service listening? → Credentials valid?
```

## Tools

| Tool | Use |
|---|---|
| **VPC Reachability Analyzer** | Proves or disproves a path between two resources and names the blocking component |
| **VPC Flow Logs** | `ACCEPT` / `REJECT` records per ENI; shows which layer dropped traffic |
| `nc -zv host port` | TCP reachability test from the instance |
| `nslookup` / `dig` | DNS |
| `curl -v` | HTTP/TLS detail |
| CloudTrail | Who called what (SSM sessions, API denials) |

## 1. EC2 cannot connect to RDS

| Observation | Cause | Fix |
|---|---|---|
| `ERROR 2003 (HY000): Can't connect ... (110)` | `db-sg` has no rule for 3306 from `app-sg` | Add the rule, referencing `app-sg` as source |
| Same, rule exists | App is in a different VPC or `app-sg` is not attached to the instance | Check ENI security groups |
| Same | `app-sg` egress was tightened and lacks 3306 | Add outbound 3306 → `db-sg` |
| Same | Custom NACL on DB subnet blocks 3306 or ephemeral return ports | Allow 3306 in and 1024-65535 out |
| `Unknown MySQL server host` | Wrong endpoint, or VPC DNS disabled | Check endpoint; enable DNS resolution |
| `Access denied for user` | Network is fine; credentials/grants wrong | Fix user, host, password; check secret rotation |
| Works until failover, then fails | App cached the IP | Use DNS endpoint and reconnect logic |

**Flow log signature:** `REJECT` on the DB ENI port 3306 means a security group/NACL problem; no log entry at all means traffic never arrived (routing or wrong ENI).

## 2. SSM session cannot start

| Observation | Cause | Fix |
|---|---|---|
| Instance not listed under Fleet Manager | Missing instance profile or role policy | Attach `AmazonSSMManagedInstanceCore` |
| Profile attached, still offline | No outbound 443 to SSM | Check `private-app-rt` NAT route and `app-sg` egress 443, or add `ssm`, `ssmmessages`, `ec2messages` interface endpoints |
| Using interface endpoints, still offline | Endpoint SG blocks 443 from the instance, or Private DNS off | Allow 443 from `app-sg`; enable Private DNS |
| `TargetNotConnected` from CLI | Agent not running or instance stopped | Check agent status/system log |
| `AccessDeniedException ... ssm:StartSession` | The **user** lacks permission | Update the user's IAM policy |

## 3. Private instance has no internet

| Check | Command / Fix |
|---|---|
| Route to NAT present and `active` | `aws ec2 describe-route-tables --route-table-ids $APP_RT` |
| Route state `blackhole` | NAT Gateway was deleted → create a new one and update the route |
| NAT in a **public** subnet | Moving it fixes "NAT has no internet" |
| Public subnet route to IGW | `public-rt` needs `0.0.0.0/0 → igw` |
| NAT has an Elastic IP | Verify allocation |
| SG egress | Allow 443 / 80 outbound |
| DNS | `nslookup example.com` |

Test: `curl -sv https://checkip.amazonaws.com` should return the **NAT's Elastic IP**.

## 4. S3 access fails from the private subnet

| Symptom | Fix |
|---|---|
| Timeout | Endpoint not associated with `private-app-rt`; or no NAT and no endpoint |
| `AccessDenied` | Check instance role policy, bucket policy (`aws:sourceVpce`), and endpoint policy: all must allow |
| `Could not connect to the endpoint URL` with region mismatch | Set `AWS_DEFAULT_REGION` to the bucket's region |

## 5. Application unreachable from the internet (if you add an ALB)

| Symptom | Fix |
|---|---|
| ALB timeout | ALB in public subnets; `alb-sg` inbound 80/443; IGW route |
| 502/503/504 | Target health, `app-sg` allows ALB SG on the app port |

## Incident template

```
Source → Destination (IP, port):
Expected path:
Reachability Analyzer / Flow Log result:
Blocking component:
Fix:
Prevention:
```
