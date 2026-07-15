# PROJECT 05: Social Media API
## RDS + Route53 + WAF + CloudFront CDN

---

## Project Prompt

```
Create a complete Social Media Platform with enterprise AWS services:

BACKEND:
- Python FastAPI
- PostgreSQL on RDS (Multi-AZ)
- Redis (ElastiCache)
- S3 for media storage
- SQS for async tasks

FEATURES:
- User profiles with follow/unfollow
- Posts with text, images, videos
- Like, comment, share functionality
- News feed algorithm (chronological + popularity)
- Direct messaging
- Notifications
- Search functionality
- Rate limiting and abuse prevention

ENDPOINTS:
Users:
- POST /api/v1/users/register
- POST /api/v1/users/login
- GET /api/v1/users/{username} - Public profile
- PUT /api/v1/users/profile - Update profile
- POST /api/v1/users/{id}/follow
- DELETE /api/v1/users/{id}/follow
- GET /api/v1/users/{id}/followers
- GET /api/v1/users/{id}/following

Posts:
- GET /api/v1/feed - News feed
- POST /api/v1/posts - Create post (with media upload)
- GET /api/v1/posts/{id}
- DELETE /api/v1/posts/{id}
- POST /api/v1/posts/{id}/like
- GET /api/v1/posts/{id}/comments
- POST /api/v1/posts/{id}/comments
- POST /api/v1/posts/{id}/share

Media:
- POST /api/v1/media/upload - Upload to S3
- GET /api/v1/media/{key} - Presigned URL

Search:
- GET /api/v1/search/users?q=
- GET /api/v1/search/posts?q=

AWS SERVICES:
- RDS PostgreSQL (db.t3.micro, Multi-AZ, encrypted)
- ElastiCache Redis (cache.t3.micro)
- S3 bucket for media
- CloudFront distribution (CDN)
- Route53 hosted zone
- WAF Web ACL
- ACM certificates

CLOUDFRONT CONFIGURATION:
- Origin: ALB
- Origin Access Identity for S3
- Cache behaviors for static assets
- Custom error pages
- Price class: Use only US/EU

WAF RULES:
- Rate limiting (2000 requests/5min per IP)
- AWS Managed Rules (Common Rule Set)
- SQL injection protection
- XSS protection
- Geographic blocking (optional)
- IP blocking (manual)

ROUTE53:
- Hosted zone for domain
- A record → ALB (alias)
- AAAA record → ALB (alias)
- Health checks

PROJECT STRUCTURE:
social-media-api/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── models/
│   ├── schemas/
│   ├── routes/
│   ├── services/
│   └── utils/
├── infrastructure/
│   ├── rds-setup.sh
│   ├── s3-setup.sh
│   ├── cloudfront-setup.sh
│   ├── route53-setup.sh
│   ├── waf-setup.sh
│   └── full-setup.sh
├── Dockerfile
├── docker-compose.yml
└── README.md

Provide complete application code and AWS setup scripts using AWS CLI.
```

---

## Architecture

```
                    Internet
                       │
                ┌──────▼──────┐
                │  Route53     │
                │  (DNS)       │
                └──────┬──────┘
                       │
                ┌──────▼──────┐
                │  CloudFront  │  ← CDN (caches static + media)
                │  (CDN)       │
                └──┬───────┬──┘
                   │       │
        ┌──────────▼┐   ┌──▼──────────┐
        │  S3 Bucket│   │  WAF        │  ← Web Application Firewall
        │  (Media)  │   │  (Security) │
        └───────────┘   └──────┬──────┘
                               │
                        ┌──────▼──────┐
                        │     ALB     │
                        │  (HTTPS)    │
                        └──┬───────┬──┘
                           │       │
              ┌────────────▼┐   ┌──▼────────────┐
              │ Private AZ-a │ │ Private AZ-b   │
              │ ┌──────────┐ │ │ ┌──────────┐  │
              │ │ EC2/App  │ │ │ │ EC2/App  │  │
              │ │ + Redis  │ │ │ │ + Redis  │  │
              │ └──────────┘ │ │ └──────────┘  │
              └──────┬───────┘ └──────┬────────┘
                     │                │
              ┌──────▼────────────────▼──────┐
              │     RDS PostgreSQL            │
              │     Multi-AZ (Primary +       │
              │     Standby)                  │
              │     Encrypted                 │
              └──────────────────────────────┘
```

---

## Step-by-Step Implementation

### Step 1: RDS Setup
```bash
# Create DB Subnet Group
aws rds create-db-subnet-group \
  --db-subnet-group-name social-media-db-subnet \
  --db-subnet-group-description "DB subnet group for social media" \
  --subnet-ids "$PRIV_SUB_A $PRIV_SUB_B"

# Create RDS Instance (Multi-AZ)
aws rds create-db-instance \
  --db-instance-identifier social-media-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --engine-version 15 \
  --master-username admin \
  --master-user-password $(openssl rand -base64 16) \
  --allocated-storage 20 \
  --storage-type gp3 \
  --storage-encrypted \
  --multi-az \
  --vpc-security-group-ids "$APP_SG" \
  --db-subnet-group-name social-media-db-subnet \
  --backup-retention-period 7 \
  --skip-final-sample-backup
```

### Step 2: S3 Bucket
```bash
# Create bucket
aws s3api create-bucket --bucket social-media-media-$(date +%s) \
  --region us-east-1

# Block public access
aws s3api put-public-access-block --bucket $BUCKET_NAME \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

### Step 3: CloudFront
```bash
# Create Origin Access Identity
OAI_ID=$(aws cloudfront create-cloud-front-origin-access-identity \
  --cloud-front-origin-access-identity-config \
    CallerReference=$(date +%s),Comment="Social Media OAI" \
  --query 'CloudFrontOriginAccessIdentity.Id' --output text)

# Create distribution
aws cloudfront create-distribution --distribution-config file://cf-config.json
```

### Step 4: WAF
```bash
# Create Web ACL
WAF_ARN=$(aws wafv2 create-web-acl \
  --name social-media-waf \
  --scope REGIONAL \
  --default-action Allow={} \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=social-media-waf \
  --rules file://waf-rules.json \
  --query 'Summary.ARN' --output text)

# Associate with ALB
aws wafv2 associate-web-acl --web-acl-arn $WAF_ARN --resource-arn $ALB_ARN
```

### Step 5: Route53
```bash
# Create hosted zone
ZONE_ID=$(aws route53 create-hosted-zone --name yourdomain.com \
  --query 'HostedZone.Id' --output text | cut -d'/' -f3)

# Create alias record to ALB
aws route53 change-resource-record-sets --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "yourdomain.com",
        "Type": "A",
        "AliasTarget": {
          "DNSName": "'$ALB_DNS'",
          "HostedZoneId": "'$ALB_ZONE_ID'",
          "EvaluateTargetHealth": true
        }
      }
    }]
  }'
```

---

## Verification Checklist
- [ ] RDS Multi-AZ instance running and accessible
- [ ] S3 bucket configured with OAI for CloudFront
- [ ] CloudFront distribution serving content
- [ ] WAF rules blocking malicious requests
- [ ] Route53 resolving domain to ALB
- [ ] HTTPS working with ACM certificate
- [ ] Media uploads going to S3
- [ ] All API endpoints functional

---

## Cost Estimate
- EC2 2x t3.micro: ~$16/month
- RDS db.t3.micro Multi-AZ: ~$25/month
- ElastiCache: ~$12/month
- ALB: ~$22/month
- CloudFront: ~$5-20/month (varies by traffic)
- S3: ~$1-5/month
- NAT Gateway: ~$33/month
- Route53: ~$1/month
- WAF: ~$5/month + rules
- **Total: ~$120-150/month**
