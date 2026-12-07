# S3 Gateway VPC Endpoint

## What it is

A **gateway endpoint** is a route-table target that sends S3 traffic over the **AWS private network** instead of through a NAT Gateway and the public internet. It is available for **S3 and DynamoDB** and has **no hourly or data-processing charge**.

| | Via NAT Gateway | Via S3 Gateway Endpoint |
|---|---|---|
| Path | Private subnet → NAT → IGW → internet → S3 | Private subnet → endpoint → S3 (AWS backbone) |
| Needs internet gateway / NAT | Yes | No |
| Cost | NAT hourly + **per-GB processing** | **Free** |
| Exposure to internet | Traffic leaves via a public IP | None |
| Policy control | IAM only | IAM + **endpoint policy** + bucket `aws:sourceVpce` condition |

## How it works

1. Creating the endpoint adds a route to each chosen route table: destination **S3 managed prefix list** → target `vpce-xxxx`.
2. That route is more specific than `0.0.0.0/0 → NAT`, so S3 traffic uses it.
3. The application code does **not change**. It still calls `s3.us-east-1.amazonaws.com`. Only the route differs.

> Gateway endpoints work only for clients **inside the VPC** (not on-premises or other regions). For those, use an S3 *interface* endpoint.

## Create

```bash
VPCE_ID=$(aws ec2 create-vpc-endpoint \
  --vpc-id $VPC_ID \
  --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.${AWS_REGION}.s3 \
  --route-table-ids $APP_RT \
  --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=s3-gateway-endpoint}]' \
  --query VpcEndpoint.VpcEndpointId --output text)
```

Associate it with the **private app route table** (and any other table whose subnets need S3). It is not needed on the public or DB route tables unless those tiers call S3.

## Endpoint policy (restrict what can go through it)

Default is full access. Tighten it to your bucket (plus the buckets AWS itself needs, such as Amazon Linux package repos, if you use the endpoint for them):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAppBucket",
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject", "s3:PutObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::<APP_BUCKET>",
        "arn:aws:s3:::<APP_BUCKET>/*"
      ]
    },
    {
      "Sid": "AllowAmazonLinuxRepos",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::al2023-repos-${AWS_REGION}-de612dc2/*"
    }
  ]
}
```

```bash
aws ec2 modify-vpc-endpoint --vpc-endpoint-id $VPCE_ID --policy-document file://endpoint-policy.json
```

## Bucket policy: only accept traffic from the endpoint

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyUnlessFromVpcEndpoint",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::<APP_BUCKET>", "arn:aws:s3:::<APP_BUCKET>/*"],
    "Condition": { "StringNotEquals": { "aws:sourceVpce": "<VPCE_ID>" } }
  }]
}
```

> **Caution:** this blocks *everyone* not using the endpoint, including you in the console and admin roles. Test with a throwaway bucket, and add an exception for an admin role (`aws:PrincipalArn`) so you do not lock yourself out.

Also enable on the bucket: Block Public Access, default encryption (SSE-S3 or SSE-KMS), versioning, and a `aws:SecureTransport` deny for HTTP.

## Practical demonstration (from the private app server, via SSM)

```bash
# 1. Upload and read through the endpoint
echo "hello from private subnet" > test.txt
aws s3 cp test.txt s3://<APP_BUCKET>/test.txt
aws s3 ls s3://<APP_BUCKET>/

# 2. Show the route that carries it
aws ec2 describe-route-tables --route-table-ids $APP_RT \
  --query 'RouteTables[0].Routes[?GatewayId!=`local`]'
# expect: DestinationPrefixListId: pl-xxxx  -> GatewayId: vpce-xxxx

# 3. Prove it does not need NAT: remove the 0.0.0.0/0 -> NAT route (temporarily) and retry step 1.
#    S3 still works; general internet (curl https://example.com) fails.
#    (Re-add the NAT route afterwards.)
```

Screenshot for the portfolio: `s3-endpoint.png` (endpoint details + route table entry).

## Verify the endpoint

```bash
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids $VPCE_ID \
  --query 'VpcEndpoints[0].[State,ServiceName,RouteTableIds]'
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| S3 calls time out in the private subnet | Endpoint not associated with that subnet's route table | Associate the route table with the endpoint |
| `AccessDenied` through the endpoint | Endpoint policy, IAM policy, or bucket policy denies it | All three must allow; check each |
| Cross-region bucket fails | Gateway endpoints reach S3 in the **same region** only | Use the NAT path or a regional design |
| Still seeing S3 in NAT data processed | Route table missing the prefix-list route, or traffic from another subnet | Check routes; use VPC Flow Logs / Cost Explorer |
| Locked out after bucket policy | `aws:sourceVpce` deny applies to all principals | Use a break-glass admin exception |

## Gateway vs interface endpoint

| | Gateway | Interface (PrivateLink) |
|---|---|---|
| Services | S3, DynamoDB | Most AWS services (and S3) |
| Implemented as | Route table entry | ENI with private IP in your subnet |
| Cost | Free | Hourly per AZ + per GB |
| Reachable from on-prem / peered VPC | No | Yes |
