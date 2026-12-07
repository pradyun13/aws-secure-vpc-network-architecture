# Keyless Administration with AWS Systems Manager (SSM) Session Manager

## Why replace SSH

| SSH | SSM Session Manager |
|---|---|
| Open inbound port 22 | **No inbound ports** |
| Key pairs to create, distribute, rotate, lose | **No keys**; authenticates with IAM |
| Bastion host to patch and pay for | No bastion |
| Logs only if you build them | Sessions can be logged to CloudWatch / S3; API calls in CloudTrail |
| Access via network location | Access via IAM identity and conditions (MFA, tags) |

The SSM agent on the instance makes **outbound HTTPS (443)** connections to the SSM service. Nothing connects in, so the instance can stay fully private.

## Requirements

1. **SSM Agent** installed (preinstalled on Amazon Linux 2/2023 and recent Ubuntu AMIs).
2. **IAM instance profile** with `AmazonSSMManagedInstanceCore` (see `iam-roles.md`).
3. **Outbound path to SSM endpoints** on 443. Either:
   - the **NAT Gateway** (this project), or
   - three **interface VPC endpoints**: `com.amazonaws.<region>.ssm`, `ssmmessages`, `ec2messages` (fully private, no NAT).
4. The user running the session needs IAM permission `ssm:StartSession`.
5. Session Manager plugin installed locally if using the CLI.

## Connect

```bash
aws ssm start-session --target i-0123456789abcdef0
```

Or Console: **EC2 → Instance → Connect → Session Manager**.

## Verify the instance is managed

```bash
aws ssm describe-instance-information \
  --query 'InstanceInformationList[].[InstanceId,PingStatus,PlatformName]' --output table
```

`PingStatus` must be `Online`.

## Port forwarding to the private database (no bastion, no public DB)

For temporary access from a laptop with a SQL client, tunnel through the app server:

```bash
aws ssm start-session --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["<rds-endpoint>"],"portNumber":["3306"],"localPortNumber":["3307"]}'

mysql -h 127.0.0.1 -P 3307 -u admin -p
```

The tunnel is authenticated by IAM, logged by CloudTrail, and RDS remains private.

## Auditing

- **CloudTrail** records `StartSession` events.
- Session Manager preferences: enable CloudWatch Logs or S3 logging of session output, KMS encryption, idle timeout.
- Restrict who may start sessions with IAM conditions on `ssm:resourceTag/*`.

## Disable SSH completely

`app-sg` has **no inbound rules**. Launch instances **without a key pair**:

```bash
aws ec2 run-instances ... --iam-instance-profile Name=app-ec2-profile \
  --security-group-ids $APP_SG --subnet-id $APP_A \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled   # no --key-name
```

## Troubleshooting: instance not showing in Session Manager

| Check | Fix |
|---|---|
| Instance profile missing `AmazonSSMManagedInstanceCore` | Attach it; wait a few minutes or reboot |
| No outbound 443 path | NAT route in `private-app-rt`, or SSM interface endpoints |
| `app-sg` egress blocks 443 | Allow 443 outbound |
| DNS hostnames/resolution disabled (with endpoints) | Enable both on the VPC; enable Private DNS on the endpoints |
| Agent stopped | `sudo systemctl status amazon-ssm-agent` (via console serial or relaunch) |
