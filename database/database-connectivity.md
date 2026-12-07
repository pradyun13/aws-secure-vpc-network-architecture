# Database Connectivity (Application EC2 → RDS MySQL)

## Practical demonstration

All commands run **on the private app server through SSM Session Manager**. No SSH, no public IPs.

```
EC2 Application Server (10.0.11.x, private-app-a)
        │
        └── TCP 3306 → RDS MySQL (10.0.21.x, private-db-a)
                       path: local route (10.0.0.0/16), inside the VPC
                       allowed by: db-sg inbound 3306 from app-sg
```

### 1. Start a session

```bash
aws ssm start-session --target <instance-id>
```

### 2. Install a MySQL client

```bash
sudo dnf install -y mariadb105        # Amazon Linux 2023
# or: sudo apt-get install -y mysql-client
```

### 3. Check DNS resolves to a private IP

```bash
nslookup secure-vpc-mysql.xxxxxxxx.us-east-1.rds.amazonaws.com
# Expect an address in 10.0.21.0/24 or 10.0.22.0/24, never a public IP
```

### 4. Check the network path

```bash
nc -zv <rds-endpoint> 3306        # "Connection ... succeeded"
```

### 5. Connect (credentials from Secrets Manager)

```bash
SECRET=$(aws secretsmanager get-secret-value --secret-id <secret-arn> --query SecretString --output text)
DB_USER=$(echo "$SECRET" | jq -r .username)
DB_PASS=$(echo "$SECRET" | jq -r .password)

mysql -h <rds-endpoint> -u "$DB_USER" -p"$DB_PASS" --ssl-mode=REQUIRED -e "SELECT NOW(), @@hostname, CURRENT_USER();"
```

Download the RDS CA bundle for certificate verification in production: `https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem` (`--ssl-ca=global-bundle.pem --ssl-mode=VERIFY_IDENTITY`).

### 6. Prove it is private (negative tests)

| Test | Expected result |
|---|---|
| `nslookup <rds-endpoint>` from your laptop | Resolves to a **private** 10.x address, or does not resolve outside the VPC |
| `mysql -h <rds-endpoint>` from your laptop | Times out |
| Remove `app-sg` from `db-sg`, retry from EC2 | Times out (shows the SG is the gate) |
| From the DB subnet, `curl https://example.com` | Impossible: no route (demonstrate with Reachability Analyzer) |
| Reachability Analyzer: Internet Gateway → RDS ENI, port 3306 | **Not reachable** |

Screenshots for the portfolio: `rds-configuration.png` (shows *Publicly accessible: No*) and `ssm-session.png` (the successful query).

## Application connection example (Python)

```python
import json, boto3, pymysql

secret = json.loads(boto3.client("secretsmanager").get_secret_value(SecretId="<secret-arn>")["SecretString"])
conn = pymysql.connect(
    host="<rds-endpoint>", user=secret["username"], password=secret["password"],
    database="appdb", ssl={"ca": "/opt/rds/global-bundle.pem"}, connect_timeout=5,
)
```

## Connection flow in detail

1. App resolves the RDS endpoint (VPC DNS at `10.0.0.2`) → private IP.
2. Route table lookup: destination is in `10.0.0.0/16` → `local`.
3. `app-sg` egress: 3306 to `db-sg` allowed.
4. `db-sg` ingress: 3306 from `app-sg` allowed.
5. TLS handshake and MySQL authentication.
6. Response returns automatically (stateful security groups).

## Failure modes and where to look

| Symptom | Likely cause |
|---|---|
| `ERROR 2003 ... (110)` timeout | `db-sg` doesn't reference `app-sg`; `app-sg` egress blocks 3306; wrong subnet group/VPC |
| `ERROR 1045 Access denied` | Wrong user/password; user host restriction; rotated secret |
| `Unknown MySQL server host` | Wrong endpoint; VPC DNS resolution disabled |
| `SSL connection error` | Client lacks CA bundle; `require_secure_transport` on and client not using TLS |
| Intermittent failures after failover | Application caches the IP; use the endpoint DNS name and retries |

See `troubleshooting/connectivity-issues.md` for the full runbook.
