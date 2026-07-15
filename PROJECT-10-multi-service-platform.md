# PROJECT 10: Multi-Service Platform
## Full Stack: K8s + Helm + Terraform + CI/CD + Production

---

## Project Prompt

```
Create a complete Multi-Service Platform - the capstone project combining ALL skills:

ARCHITECTURE:
Microservices architecture with 5 services deployed on Kubernetes

SERVICES:
1. API Gateway (nginx or Kong)
2. User Service (Go)
3. Product Service (Python FastAPI)
4. Order Service (Node.js)
5. Notification Service (Python)

SERVICE DETAILS:

1. API Gateway:
   - Rate limiting per client
   - Authentication/Authorization
   - Request routing to services
   - Response caching
   - API versioning
   - CORS handling
   - Request/response logging

2. User Service (Go):
   - User registration and authentication (JWT)
   - Profile management
   - Role-based access control
   - User preferences
   - gRPC for inter-service communication

3. Product Service (FastAPI):
   - Product catalog management
   - Category management
   - Search with Elasticsearch
   - Image upload to S3
   - Inventory sync
   - gRPC server for inter-service

4. Order Service (Node.js):
   - Shopping cart management
   - Order creation and management
   - Payment processing (mock)
   - Order status tracking
   - Event publishing (RabbitMQ/Kafka)

5. Notification Service (Python):
   - Email notifications (SES)
   - Push notifications
   - SMS (SNS)
   - WebSocket for real-time
   - Notification preferences

INFRASTRUCTURE (Terraform):
- AWS VPC with public/private subnets across 3 AZs
- EKS Cluster (managed Kubernetes)
- ECR repositories for each service
- RDS PostgreSQL (Multi-AZ)
- ElastiCache Redis Cluster
- S3 buckets
- Route53 + ACM
- CloudFront CDN
- WAF v2
- SNS + SQS
- CloudWatch monitoring

KUBERNETES:
- Helm charts for each service
- Namespace per environment (dev, staging, prod)
- ConfigMaps and Secrets
- NetworkPolicies
- PodDisruptionBudgets
- HorizontalPodAutoscalers
- Ingress with TLS
- Service mesh (Istio optional)

CI/CD (GitHub Actions):
- Monorepo or multi-repo
- Pipeline per service
- Build → Test → Scan → Push → Deploy
- Multi-stage: dev → staging → production
- Manual approval for production
- Rollback capability

TERRAFORM STRUCTURE:
terraform/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── production/
├── modules/
│   ├── vpc/
│   ├── eks/
│   ├── rds/
│   ├── elasticache/
│   ├── s3/
│   ├── cloudfront/
│   ├── route53/
│   ├── waf/
│   └── monitoring/
├── main.tf
├── variables.tf
├── outputs.tf
└── backend.tf

PROJECT STRUCTURE:
multi-service-platform/
├── services/
│   ├── api-gateway/
│   │   ├── nginx.conf
│   │   ├── Dockerfile
│   │   └── k8s/
│   ├── user-service/
│   │   ├── main.go
│   │   ├── go.mod
│   │   ├── Dockerfile
│   │   └── k8s/
│   ├── product-service/
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── k8s/
│   ├── order-service/
│   │   ├── src/
│   │   ├── package.json
│   │   ├── Dockerfile
│   │   └── k8s/
│   └── notification-service/
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       └── k8s/
├── helm-charts/
│   ├── platform/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   └── services/
│       ├── user-service/
│       ├── product-service/
│       ├── order-service/
│       └── notification-service/
├── terraform/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── cd-staging.yml
│       └── cd-production.yml
├── scripts/
│   ├── setup-dev.sh
│   ├── deploy.sh
│   ├── rollback.sh
│   └── monitoring.sh
├── docs/
│   ├── architecture.md
│   ├── runbook.md
│   └── api-docs.md
└── docker-compose.yml (local dev)

Provide complete code for all 5 services, all Helm charts, all Terraform files, complete CI/CD pipeline, and deployment scripts.
```

---

## Complete Architecture

```
                                Internet
                                   │
                            ┌──────▼──────┐
                            │  Route53     │
                            │  (DNS)       │
                            └──────┬──────┘
                                   │
                        ┌──────────▼──────────┐
                        │  CloudFront CDN      │
                        │  (Static + API)      │
                        └──────┬──────────────┘
                               │
                        ┌──────▼──────┐
                        │     WAF     │
                        │  v2         │
                        └──────┬──────┘
                               │
                        ┌──────▼──────┐
                        │     ALB     │
                        │  (HTTPS)    │
                        └──────┬──────┘
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                    EKS Cluster                               │
│                 (3 Worker Nodes, 3 AZs)                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Namespace: production                                  │ │
│  │                                                          │ │
│  │  ┌──────────────┐                                       │ │
│  │  │ API Gateway  │                                       │ │
│  │  │ (Ingress)    │                                       │ │
│  │  └──────┬───────┘                                       │ │
│  │         │                                                │ │
│  │  ┌──────┼──────────────────────────────────────────┐    │ │
│  │  │      │                                          │    │ │
│  │  │  ┌───▼────┐  ┌──────────┐  ┌──────────┐       │    │ │
│  │  │  │  User  │  │ Product  │  │  Order   │       │    │ │
│  │  │  │ Service│  │ Service  │  │ Service  │       │    │ │
│  │  │  │ (Go)   │  │(FastAPI) │  │ (Node)   │       │    │ │
│  │  │  │ 3 pods │  │ 3 pods   │  │ 3 pods   │       │    │ │
│  │  │  └───┬────┘  └────┬─────┘  └────┬─────┘       │    │ │
│  │  │      │            │             │              │    │ │
│  │  │      └────────────┼─────────────┘              │    │ │
│  │  │                   │                            │    │ │
│  │  │            ┌──────▼──────┐                     │    │ │
│  │  │            │ Notification│                     │    │ │
│  │  │            │  Service    │                     │    │ │
│  │  │            │  (Python)   │                     │    │ │
│  │  │            │  2 pods     │                     │    │ │
│  │  │            └─────────────┘                     │    │ │
│  │  └────────────────────────────────────────────────┘    │ │
│  │                                                          │ │
│  │  ┌────────────────────────────────────────────────────┐ │ │
│  │  │  Stateful Services                                 │ │ │
│  │  │  ┌──────────────┐  ┌──────────────┐              │ │ │
│  │  │  │ PostgreSQL   │  │ Redis        │              │ │ │
│  │  │  │ (RDS)        │  │ (ElastiCache)│              │ │ │
│  │  │  └──────────────┘  └──────────────┘              │ │ │
│  │  └────────────────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Namespace: monitoring                                  │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │ │
│  │  │ Prometheus  │  │  Grafana    │  │  Jaeger     │   │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘   │ │
│  └─────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────┘

CI/CD Pipeline:
GitHub → Actions → Build → Test → Scan → Push ECR → Deploy EKS
                                    │              │
                                    │   ┌──────────▼──────────┐
                                    │   │ dev → staging → prod │
                                    │   │ (auto)   (manual)    │
                                    │   └──────────────────────┘
                                    ▼
                              Trivy/Snyk scan
                              SonarQube analysis
```

---

## Terraform EKS Module

### modules/eks/main.tf
```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"

  cluster_name    = "${var.project_name}-eks"
  cluster_version = "1.28"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  eks_managed_node_groups = {
    general = {
      desired_size   = 3
      min_size       = 2
      max_size       = 10
      instance_types = ["t3.medium"]
      labels = {
        role = "general"
      }
    }
  }

  cluster_endpoint_public_access = true

  tags = {
    Environment = var.environment
    Project     = var.project_name
  }
}

# ECR Repositories
resource "aws_ecr_repository" "services" {
  for_each = toset([
    "api-gateway",
    "user-service",
    "product-service",
    "order-service",
    "notification-service"
  ])

  name                 = each.key
  image_tag_mutability = "MUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }

  encryption_configuration {
    encryption_type = "AES256"
  }
}
```

---

## GitHub Actions CI/CD

### .github/workflows/ci.yml
```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
    paths:
      - 'services/**'
      - '.github/workflows/**'

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      services: ${{ steps.changes.outputs.services }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v2
        id: changes
        with:
          filters: |
            user-service:
              - 'services/user-service/**'
            product-service:
              - 'services/product-service/**'
            order-service:
              - 'services/order-service/**'

  test:
    needs: detect-changes
    if: needs.detect-changes.outputs.services != '[]'
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: ${{ fromJSON(needs.detect-changes.outputs.services) }}
    steps:
      - uses: actions/checkout@v4
      - name: Test ${{ matrix.service }}
        run: |
          cd services/${{ matrix.service }}
          docker compose -f docker-compose.test.yml up --abort-on-container-exit

  security-scan:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          severity: 'CRITICAL,HIGH'

  build-and-push:
    needs: [test, security-scan]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [user-service, product-service, order-service, notification-service, api-gateway]
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: us-east-1
      - uses: aws-actions/amazon-ecr-login@v2
      - uses: docker/build-push-action@v5
        with:
          context: services/${{ matrix.service }}
          push: true
          tags: |
            ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-east-1.amazonaws.com/${{ matrix.service }}:${{ github.sha }}
            ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-east-1.amazonaws.com/${{ matrix.service }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy-staging:
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to staging
        run: |
          helm upgrade --install platform helm-charts/platform/ \
            --namespace staging \
            --set image.tag=${{ github.sha }} \
            --set environment=staging

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production  # Requires manual approval
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to production
        run: |
          helm upgrade --install platform helm-charts/platform/ \
            --namespace production \
            --set image.tag=${{ github.sha }} \
            --set environment=production \
            --wait --timeout 10m
```

---

## Helm Platform Chart

### helm-charts/platform/Chart.yaml
```yaml
apiVersion: v2
name: platform
description: Multi-Service Platform
version: 1.0.0
dependencies:
  - name: user-service
    version: 1.0.0
    repository: "file://../services/user-service"
  - name: product-service
    version: 1.0.0
    repository: "file://../services/product-service"
  - name: order-service
    version: 1.0.0
    repository: "file://../services/order-service"
  - name: notification-service
    version: 1.0.0
    repository: "file://../services/notification-service"
```

### helm-charts/platform/values.yaml
```yaml
global:
  environment: production
  imageRegistry: 123456789.dkr.ecr.us-east-1.amazonaws.com

user-service:
  replicaCount: 3
  image:
    repository: user-service
    tag: latest

product-service:
  replicaCount: 3
  image:
    repository: product-service
    tag: latest

order-service:
  replicaCount: 3
  image:
    repository: order-service
    tag: latest

notification-service:
  replicaCount: 2
  image:
    repository: notification-service
    tag: latest
```

---

## Deployment Commands

```bash
#!/bin/bash
# Full deployment script

echo "=== Multi-Service Platform Deployment ==="

# 1. Infrastructure
cd terraform
terraform init
terraform apply -var-file=environments/production/terraform.tfvars

# 2. Configure kubectl
aws eks update-kubeconfig --name platform-eks --region us-east-1

# 3. Install infrastructure components
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace

# 4. Deploy monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace

# 5. Build and push all images
for service in user-service product-service order-service notification-service api-gateway; do
  docker build -t $service ./services/$service
  docker tag $service:latest $ECR_URI/$service:latest
  docker push $ECR_URI/$service:latest
done

# 6. Deploy platform
helm upgrade --install platform helm-charts/platform/ \
  --namespace production --create-namespace \
  --set global.environment=production

echo "=== Deployment Complete ==="
kubectl get pods -n production
kubectl get ingress -n production
```

---

## Monitoring & Alerting

```yaml
# prometheus-rules.yaml
groups:
  - name: platform-alerts
    rules:
      - alert: HighErrorRate
        expr: sum(rate(http_requests_total{status=~"5.."}[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: High error rate detected

      - alert: HighLatency
        expr: histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m]))) > 2
        for: 5m
        labels:
          severity: warning

      - alert: PodCrashLooping
        expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
        for: 5m
        labels:
          severity: critical

      - alert: NodeMemoryPressure
        expr: node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes < 0.2
        for: 5m
        labels:
          severity: warning
```

---

## Complete Verification Checklist

### Infrastructure
- [ ] Terraform applies without errors
- [ ] VPC with 3 AZs created
- [ ] EKS cluster running (3 nodes)
- [ ] RDS Multi-AZ accessible
- [ ] ElastiCache running
- [ ] S3 buckets created
- [ ] CloudFront distribution active
- [ ] WAF rules configured
- [ ] Route53 records resolving
- [ ] ACM certificates issued

### Kubernetes
- [ ] kubectl connects to cluster
- [ ] All namespaces created
- [ ] All pods running (no CrashLoopBackOff)
- [ ] HPA scaling correctly
- [ ] Ingress routing traffic
- [ ] Services communicating
- [ ] ConfigMaps/Secrets loaded
- [ ] PersistentVolumes bound
- [ ] NetworkPolicies enforced

### CI/CD
- [ ] GitHub Actions triggers on push
- [ ] Tests passing in pipeline
- [ ] Security scans clean
- [ ] Docker images building
- [ ] Images pushing to ECR
- [ ] Staging auto-deploys
- [ ] Production requires approval
- [ ] Rollback works

### Application
- [ ] All 5 services responding
- [ ] User registration/login working
- [ ] Products can be listed/created
- [ ] Orders processing correctly
- [ ] Notifications sending
- [ ] API Gateway rate limiting
- [ ] Inter-service communication (gRPC)
- [ ] Event publishing working

### Monitoring
- [ ] Prometheus scraping metrics
- [ ] Grafana dashboards showing data
- [ ] Alerts firing correctly
- [ ] Logs aggregating in CloudWatch
- [ ] Traces visible in Jaeger

---

## Cost Estimate
- EKS Cluster: ~$73/month
- EC2 3x t3.medium: ~$42/month
- RDS db.t3.medium Multi-AZ: ~$60/month
- ElastiCache: ~$25/month
- ALB: ~$22/month
- NAT Gateway: ~$33/month
- CloudFront: ~$10/month
- S3: ~$5/month
- Route53 + ACM: ~$2/month
- WAF: ~$5/month
- CloudWatch: ~$10/month
- **Total: ~$290/month**

---

## Final Skills Summary

By completing all 10 projects, you have mastered:

1. ✅ Linux administration and Nginx
2. ✅ Docker and Docker Compose
3. ✅ CI/CD with GitHub Actions
4. ✅ Docker Hub and ECR
5. ✅ AWS VPC design
6. ✅ Application Load Balancer
7. ✅ Auto Scaling Groups
8. ✅ RDS PostgreSQL (Multi-AZ)
9. ✅ ElastiCache Redis
10. ✅ Route53 DNS
11. ✅ WAF v2
12. ✅ CloudFront CDN
13. ✅ ECS Fargate
14. ✅ Terraform (IaC)
15. ✅ Kubernetes (k3s and EKS)
16. ✅ Helm charts
17. ✅ Microservices architecture
18. ✅ gRPC inter-service communication
19. ✅ Event-driven architecture
20. ✅ Monitoring and alerting
