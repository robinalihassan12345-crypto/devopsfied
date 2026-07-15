# PROJECT 06: Project Management Tool
## ECS Fargate Deployment

---

## Project Prompt

```
Create a complete Project Management Tool deployed on ECS Fargate:

BACKEND:
- Node.js Express API
- PostgreSQL (RDS)
- Redis (ElastiCache)
- WebSockets for real-time updates
- File attachments (S3)

FEATURES:
- Workspaces with team members
- Projects with boards, lists, cards (Kanban style)
- Task assignments, due dates, labels, priorities
- Real-time collaboration (drag-and-drop)
- Activity log
- File attachments
- Email notifications (SES)

ENDPOINTS:
Auth:
- POST /api/auth/register
- POST /api/auth/login
- POST /api/auth/refresh

Workspace:
- GET /api/workspaces
- POST /api/workspaces
- POST /api/workspaces/:id/members

Projects:
- GET /api/workspaces/:wid/projects
- POST /api/workspaces/:wid/projects
- GET /api/projects/:id
- PUT /api/projects/:id

Boards:
- GET /api/projects/:pid/boards
- POST /api/projects/:pid/boards
- PUT /api/boards/:id

Lists:
- GET /api/boards/:bid/lists
- POST /api/boards/:bid/lists
- PUT /api/lists/:id
- PUT /api/lists/:id/reorder

Cards:
- GET /api/lists/:lid/cards
- POST /api/lists/:lid/cards
- PUT /api/cards/:id
- PUT /api/cards/:id/reorder
- POST /api/cards/:id/assign
- POST /api/cards/:id/attachments

Real-time:
- WebSocket: ws://host/ws - Live board updates

AWS ECS DEPLOYMENT:
- ECR repository for Docker image
- ECS Cluster (Fargate)
- Task Definition (Fargate, 0.5 vCPU, 1GB RAM)
- Service with desired count 2
- ALB integration
- CloudWatch logging
- IAM roles for task execution

ECS CONFIGURATION:
- Cluster: project-manager-cluster
- Task Definition: project-manager-task
- Service: project-manager-service
- Launch Type: Fargate
- Platform Version: LATEST
- Network Mode: awsvpc
- Assign Public IP: No (private subnets)
- Security Groups: App SG from ALB

CONTAINER CONFIGURATION:
- Port mapping: 3000
- Environment variables from Secrets Manager
- CloudWatch log group: /ecs/project-manager
- Health check: GET /health

INFRASTRUCTURE:
- VPC (reuse from Project 04 or create new)
- ALB with HTTPS
- ECS in private subnets
- RDS PostgreSQL
- ElastiCache Redis
- S3 for attachments
- ACM for SSL

PROJECT STRUCTURE:
project-manager/
├── backend/
│   ├── src/
│   │   ├── app.js
│   │   ├── routes/
│   │   ├── models/
│   │   ├── services/
│   │   ├── websocket/
│   │   └── config/
│   ├── package.json
│   └── Dockerfile
├── frontend/
│   ├── index.html
│   └── js/
├── infrastructure/
│   ├── ecr-setup.sh
│   ├── ecs-setup.sh
│   ├── task-definition.json
│   └── deploy.sh
├── docker-compose.yml
└── README.md

Provide complete application code and ECS deployment scripts.
```

---

## Architecture

```
Internet
    │
    ▼
┌──────────────┐
│     ALB      │
│  (HTTPS:443) │
└──────┬───────┘
       │
       ├──────────────────────────────────────────┐
       │              ECS Cluster                  │
       │          (Fargate Launch Type)            │
       │                                          │
       │  ┌─────────────────────────────────────┐ │
       │  │  Service (Desired: 2)               │ │
       │  │                                     │ │
       │  │  ┌────────────┐  ┌────────────┐   │ │
       │  │  │ Fargate    │  │ Fargate    │   │ │
       │  │  │ Task       │  │ Task       │   │ │
       │  │  │ Container  │  │ Container  │   │ │
       │  │  │ Port 3000  │  │ Port 3000  │   │ │
       │  │  └────────────┘  └────────────┘   │ │
       │  └─────────────────────────────────────┘ │
       │                                          │
       │  CloudWatch Logs: /ecs/project-manager   │
       └──────────────────────────────────────────┘
                         │
          ┌──────────────┼──────────────┐
          │              │              │
    ┌─────▼─────┐ ┌──────▼──────┐ ┌────▼────┐
    │    RDS    │ │ ElastiCache │ │    S3   │
    │ PostgreSQL│ │    Redis    │ │ (Files) │
    └───────────┘ └─────────────┘ └─────────┘
```

---

## Step-by-Step Implementation

### Step 1: ECR Setup
```bash
# Create ECR repository
aws ecr create-repository --repository-name project-manager \
  --image-scanning-configuration scanOnPush=true \
  --encryption-configuration encryptionType=AES256

# Login to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com
```

### Step 2: Build and Push Image
```bash
# Build
docker build -t project-manager .

# Tag
docker tag project-manager:latest \
  <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/project-manager:latest

# Push
docker push <ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/project-manager:latest
```

### Step 3: ECS Cluster
```bash
# Create cluster
aws ecs create-cluster --cluster-name project-manager-cluster

# Create CloudWatch log group
aws logs create-log-group --log-group-name /ecs/project-manager
```

### Step 4: Task Definition
```json
{
  "family": "project-manager-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "app",
      "image": "<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/project-manager:latest",
      "portMappings": [
        {
          "containerPort": 3000,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {"name": "NODE_ENV", "value": "production"}
      ],
      "secrets": [
        {
          "name": "DATABASE_URL",
          "valueFrom": "arn:aws:ssm:us-east-1:<ACCOUNT_ID>:parameter/prod/DATABASE_URL"
        },
        {
          "name": "REDIS_URL",
          "valueFrom": "arn:aws:ssm:us-east-1:<ACCOUNT_ID>:parameter/prod/REDIS_URL"
        },
        {
          "name": "JWT_SECRET",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:<ACCOUNT_ID>:secret:prod/jwt-secret"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/project-manager",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      },
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3
      }
    }
  ]
}
```

### Step 5: Register Task Definition
```bash
aws ecs register-task-definition --cli-input-json file://task-definition.json
```

### Step 6: Create ECS Service
```bash
aws ecs create-service \
  --cluster project-manager-cluster \
  --service-name project-manager-service \
  --task-definition project-manager-task \
  --desired-count 2 \
  --launch-type FARGATE \
  --platform-version LATEST \
  --network-configuration "awsvpcConfiguration={
    subnets=[$PRIV_SUB_A,$PRIV_SUB_B],
    securityGroups=[$APP_SG],
    assignPublicIp=DISABLED
  }" \
  --load-balancers targetGroupArn=$TG_ARN,containerName=app,containerPort=3000 \
  --health-check-grace-period-seconds 60
```

### Step 7: IAM Roles
```bash
# ECS Task Execution Role
aws iam create-role --role-name ecsTaskExecutionRole \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "ecs-tasks.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

aws iam attach-role-policy --role-name ecsTaskExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

# ECS Task Role (for app to access AWS services)
aws iam create-role --role-name ecsTaskRole \
  --assume-role-policy-document file://trust-policy.json

# Attach S3, SES, SSM policies
```

---

## Deployment Script
```bash
#!/bin/bash
# deploy-ecs.sh

set -e

ECR_URI="<ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/project-manager"
CLUSTER="project-manager-cluster"
SERVICE="project-manager-service"

echo "Building Docker image..."
docker build -t project-manager .

echo "Tagging image..."
docker tag project-manager:latest $ECR_URI:latest
docker tag project-manager:latest $ECR_URI:$COMMIT_SHA

echo "Pushing to ECR..."
docker push $ECR_URI:latest
docker push $ECR_URI:$COMMIT_SHA

echo "Updating ECS service..."
aws ecs update-service \
  --cluster $CLUSTER \
  --service $SERVICE \
  --force-new-deployment

echo "Waiting for deployment to stabilize..."
aws ecs wait services-stable \
  --cluster $CLUSTER \
  --services $SERVICE

echo "Deployment complete!"
```

---

## Verification Checklist
- [ ] ECR repository created and image pushed
- [ ] ECS cluster running
- [ ] Task definition registered
- [ ] Service running with 2 tasks
- [ ] Tasks in healthy state
- [ ] ALB routing traffic to tasks
- [ ] CloudWatch logs flowing
- [ ] All API endpoints working

---

## Cost Estimate
- ECS Fargate 2x 0.5vCPU/1GB: ~$30/month
- ALB: ~$22/month
- RDS db.t3.micro: ~$15/month
- ElastiCache: ~$12/month
- NAT Gateway: ~$33/month
- **Total: ~$115/month**
