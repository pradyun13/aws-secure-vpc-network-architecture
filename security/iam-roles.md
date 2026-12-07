# IAM Roles

IAM answers "is this caller **authorised**?" while security groups answer "can this packet **reach**?". Both must pass.

## Roles in this project

| Role / profile | Attached to | Purpose |
|---|---|---|
| `app-ec2-role` (instance profile) | Application EC2 | SSM access + least-privilege access to the app bucket and DB secret |
| `rds-monitoring-role` (optional) | RDS | Enhanced monitoring |

No IAM users with access keys are needed on the server. EC2 receives **temporary credentials** from the instance metadata service.

## Trust policy (EC2 can assume the role)

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

## Permissions

### 1. SSM (keyless administration)

```bash
aws iam attach-role-policy --role-name app-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
```

### 2. Application bucket access (least privilege)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::<APP_BUCKET>"
    },
    {
      "Sid": "ObjectAccess",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::<APP_BUCKET>/*"
    }
  ]
}
```

### 3. Database credentials (if stored in Secrets Manager)

```json
{
  "Effect": "Allow",
  "Action": "secretsmanager:GetSecretValue",
  "Resource": "arn:aws:secretsmanager:<REGION>:<ACCOUNT_ID>:secret:secure-vpc/rds-*"
}
```

## Create

```bash
aws iam create-role --role-name app-ec2-role --assume-role-policy-document file://trust.json
aws iam create-instance-profile --instance-profile-name app-ec2-profile
aws iam add-role-to-instance-profile --instance-profile-name app-ec2-profile --role-name app-ec2-role
```

## Best practices

- Scope `Resource` to specific ARNs. Avoid `s3:*` on `*`.
- Require **IMDSv2** on instances (`HttpTokens=required`) to blunt SSRF-based credential theft.
- Use **permissions boundaries** or SCPs for guard rails in larger organisations.
- Review with IAM Access Analyzer and the IAM policy simulator.
- Defense in depth for S3: combine this role policy with the bucket policy and endpoint policy (see `storage/s3-gateway-endpoint.md`). Access is allowed only when **all** applicable policies allow it.
