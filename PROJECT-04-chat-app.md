# PROJECT 04: Real-Time Chat Application
## Custom VPC + ALB + Auto Scaling Across Multi-AZ

---

## Project Prompt

```
Create a complete Real-Time Chat Application with production AWS infrastructure:

BACKEND:
- Go (Golang) WebSocket server for real-time messaging
- PostgreSQL for message persistence
- Redis for session management and pub/sub
- JWT authentication

FEATURES:
- Multiple chat rooms
- Direct messaging
- Message history
- Online user status
- Typing indicators
- Message read receipts
- File/image sharing (stored in S3)

ENDPOINTS:
Auth:
- POST /api/auth/register
- POST /api/auth/login
- POST /api/auth/refresh

Chat:
- GET /api/rooms - List rooms
- POST /api/rooms - Create room
- GET /api/rooms/:id/messages?limit=50&before=<id> - History
- GET /api/users/:id/dm/messages - DM history
- WebSocket: ws://host/ws?token=<jwt>

Frontend:
- Chat room list sidebar
- Real-time message display
- User presence indicators
- Message input with typing indicator
- Responsive design (works on mobile)

AWS INFRASTRUCTURE (Custom VPC):
- VPC: 10.0.0.0/16 with public/private subnets across 2 AZs
- Internet Gateway for public subnets
- NAT Gateway for private subnets
- Application Load Balancer in public subnets
- Auto Scaling Group in private subnets (2 AZs)
- EC2 instances run Docker containers
- Security Groups properly configured

VPC LAYOUT:
- Public Subnet AZ-a: 10.0.1.0/24 (ALB, NAT Gateway)
- Public Subnet AZ-b: 10.0.2.0/24 (ALB)
- Private Subnet AZ-a: 10.0.10.0/24 (App instances)
- Private Subnet AZ-b: 10.0.20.0/24 (App instances)
- Database Subnet AZ-a: 10.0.100.0/24 (if needed locally)

ALB CONFIGURATION:
- HTTP listener on port 80 (redirect to 443)
- HTTPS listener on port 443
- Target group: instances on port 8080
- Health check: GET /health
- Sticky sessions enabled (WebSocket support)
- Access logs to S3

AUTO SCALING:
- Minimum: 2 instances
- Desired: 2 instances
- Maximum: 6 instances
- CPU target tracking: 70%
- Scale-out cooldown: 300s
- Scale-in cooldown: 300s

SECURITY GROUPS:
- ALB SG: Allow 80, 443 from 0.0.0.0/0
- App SG: Allow 8080 from ALB SG only
- SSH: Allow 22 from your IP only (bastion or direct)

PROJECT STRUCTURE:
chat-app/
├── backend/
│   ├── main.go
│   ├── go.mod
│   ├── handlers/
│   ├── models/
│   ├── middleware/
│   ├── websocket/
│   └── config/
├── frontend/
│   ├── index.html
│   ├── js/
│   ├── css/
│   └── assets/
├── Dockerfile
├── docker-compose.yml
├── nginx/
│   └── nginx.conf
├── deploy/
│   ├── vpc-setup.sh
│   ├── launch-template.sh
│   └── deploy.sh
└── README.md

Provide complete Go code, frontend, Docker setup, VPC creation script (using AWS CLI), ALB setup, and Auto Scaling configuration. Include both manual AWS CLI commands and deployment scripts.
```

---

## Architecture

```
                    ┌─────────────────────────────────────────────────┐
                    │                     Internet                     │
                    └──────────────────────┬──────────────────────────┘
                                           │
                    ┌──────────────────────▼──────────────────────────┐
                    │              Application Load Balancer           │
                    │              (Public Subnets AZ-a & b)          │
                    │              Port 80 → 443 redirect             │
                    │              Port 443 → Target Group            │
                    └───────┬────────────────────────────┬───────────┘
                            │                            │
           ┌────────────────▼────────────┐  ┌────────────▼────────────────┐
           │   Private Subnet AZ-a       │  │   Private Subnet AZ-b       │
           │   10.0.10.0/24              │  │   10.0.20.0/24              │
           │                             │  │                             │
           │  ┌──────────┐ ┌──────────┐ │  │  ┌──────────┐ ┌──────────┐ │
           │  │ EC2 Inst │ │ EC2 Inst │ │  │  │ EC2 Inst │ │ EC2 Inst │ │
           │  │ (Docker) │ │ (Docker) │ │  │  │ (Docker) │ │ (Docker) │ │
           │  └──────────┘ └──────────┘ │  │  └──────────┘ └──────────┘ │
           │                             │  │                             │
           │  Auto Scaling Group         │  │                             │
           │  (Desired: 2, Max: 6)       │  │                             │
           └──────────┬──────────────────┘  └──────────────┬──────────────┘
                      │                                     │
                      │    ┌────────────────────────────┐   │
                      │    │     ElastiCache Redis       │   │
                      │    │     (Session + Pub/Sub)     │   │
                      └────┤     Multi-AZ               ├───┘
                           └────────────────────────────┘
```

---

## Step-by-Step Implementation

### Step 1: Create VPC with AWS CLI
```bash
#!/bin/bash
# vpc-setup.sh

VPC_ID=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=chat-app-vpc}]' \
  --query 'Vpc.VpcId' --output text)

# Enable DNS hostnames
aws ec2 modify-vpc-attribute --vpc-id $VPC_ID --enable-dns-hostnames

# Create Internet Gateway
IGW_ID=$(aws ec2 create-internet-gateway --query 'InternetGateway.InternetGatewayId' --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID

# Create Public Subnets
PUB_SUB_A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a --query 'Subnet.SubnetId' --output text)

PUB_SUB_B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1b --query 'Subnet.SubnetId' --output text)

# Create Private Subnets
PRIV_SUB_A=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.10.0/24 \
  --availability-zone us-east-1a --query 'Subnet.SubnetId' --output text)

PRIV_SUB_B=$(aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.20.0/24 \
  --availability-zone us-east-1b --query 'Subnet.SubnetId' --output text)

# Create Route Tables
PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $PUB_RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_SUB_A
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_SUB_B

# Create NAT Gateway
EIP_ALLOC=$(aws ec2 allocate-address --query 'AllocationId' --output text)
NAT_GW=$(aws ec2 create-nat-gateway --subnet-id $PUB_SUB_A --allocation-id $EIP_ALLOC \
  --query 'NatGateway.NatGatewayId' --output text)

# Private Route Table
PRIV_RT=$(aws ec2 create-route-table --vpc-id $VPC_ID --query 'RouteTable.RouteTableId' --output text)
aws ec2 create-route --route-table-id $PRIV_RT --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT_GW
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_SUB_A
aws ec2 associate-route-table --route-table-id $PRIV_RT --subnet-id $PRIV_SUB_B

echo "VPC=$VPC_ID PUB_SUB_A=$PUB_SUB_A PUB_SUB_B=$PUB_SUB_B PRIV_SUB_A=$PRIV_SUB_A PRIV_SUB_B=$PRIV_SUB_B"
```

### Step 2: Create Security Groups
```bash
# ALB Security Group
ALB_SG=$(aws ec2 create-security-group --group-name chat-alb-sg \
  --description "ALB Security Group" --vpc-id $VPC_ID \
  --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 443 --cidr 0.0.0.0/0

# App Security Group
APP_SG=$(aws ec2 create-security-group --group-name chat-app-sg \
  --description "App Security Group" --vpc-id $VPC_ID \
  --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress --group-id $APP_SG --protocol tcp --port 8080 --source-group $ALB_SG
```

### Step 3: Create ALB
```bash
ALB_ARN=$(aws elbv2 create-load-balancer --name chat-app-alb \
  --subnets $PUB_SUB_A $PUB_SUB_B --security-groups $ALB_SG \
  --scheme internet-facing --type application \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

# Target Group
TG_ARN=$(aws elbv2 create-target-group --name chat-app-tg \
  --protocol HTTP --port 8080 --vpc-id $VPC_ID \
  --health-check-path /health \
  --health-check-interval-seconds 30 \
  --health-check-timeout-seconds 5 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3 \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# Listener
aws elbv2 create-listener --load-balancer-arn $ALB_ARN \
  --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN
```

### Step 4: Launch Template
```bash
# Get latest Ubuntu AMI
AMI_ID=$(aws ec2 describe-images --owners amazon \
  --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" \
  "Name=state,Values=available" \
  --query 'Images | sort_by(@, &CreationDate) | [-1].ImageId' --output text)

aws ec2 create-launch-template --launch-template-name chat-app-lt \
  --version-description "v1" \
  --launch-template-data '{
    "ImageId": "'$AMI_ID'",
    "InstanceType": "t3.micro",
    "SecurityGroupIds": ["'$APP_SG'"],
    "UserData": "'$(base64 -w0 deploy/userdata.sh)'",
    "IamInstanceProfile": {"Name": "chat-app-role"},
    "BlockDeviceMappings": [{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":20,"VolumeType":"gp3"}}]
  }'
```

### Step 5: Auto Scaling Group
```bash
aws autoscaling create-auto-scaling-group --auto-scaling-group-name chat-app-asg \
  --launch-template LaunchTemplateName=chat-app-lt \
  --min-size 2 --max-size 6 --desired-capacity 2 \
  --vpc-zone-identifier "$PRIV_SUB_A,$PRIV_SUB_B" \
  --target-group-arns $TG_ARN \
  --health-check-type ELB \
  --health-check-grace-period 300

# Scaling Policy
aws autoscaling put-scaling-policy --auto-scaling-group-name chat-app-asg \
  --policy-name cpu-target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ASGAverageCPUUtilization"},
    "TargetValue": 70.0
  }'
```

---

## Verification Checklist
- [ ] VPC with public/private subnets across 2 AZs created
- [ ] NAT Gateway working (private instances can reach internet)
- [ ] ALB distributing traffic to instances
- [ ] Auto Scaling maintains 2 instances minimum
- [ ] Scaling triggers at 70% CPU
- [ ] WebSocket connections work through ALB
- [ ] Chat messages flow in real-time
- [ ] All instances can communicate with each other

---

## Cost Estimate
- VPC + NAT Gateway: ~$33/month (NAT is expensive)
- ALB: ~$22/month + LCU charges
- EC2 2x t3.micro: ~$16/month
- EBS 2x 20GB: ~$4/month
- **Total: ~$75/month**
