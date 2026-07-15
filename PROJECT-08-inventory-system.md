# PROJECT 08: Inventory Management System
## Terraform: ALB + ASG + RDS + Full Infrastructure

---

## Project Prompt

```
Create a complete Inventory Management System with full Terraform infrastructure:

BACKEND:
- Node.js Express API
- PostgreSQL on RDS
- Redis on ElastiCache
- JWT authentication

FEATURES:
- Multi-warehouse inventory tracking
- Product categories and SKU management
- Stock in/out with audit trail
- Low stock alerts
- Barcode/QR code generation
- Purchase orders
- Sales orders
- Reports and analytics
- CSV/Excel export
- Role-based access (Admin, Manager, Staff)

ENDPOINTS:
Auth:
- POST /api/auth/login
- POST /api/auth/register

Products:
- GET /api/products - List with search/filter/pagination
- POST /api/products - Create
- PUT /api/products/:id - Update
- DELETE /api/products/:id - Soft delete
- POST /api/products/:id/barcode - Generate barcode

Inventory:
- GET /api/inventory - Stock levels across warehouses
- POST /api/inventory/adjust - Stock adjustment
- GET /api/inventory/history - Audit trail
- POST /api/inventory/transfer - Transfer between warehouses

Orders:
- GET /api/purchase-orders
- POST /api/purchase-orders
- GET /api/sales-orders
- POST /api/sales-orders
- PUT /api/orders/:id/status

Reports:
- GET /api/reports/stock-valuation
- GET /api/reports/movement
- GET /api/reports/low-stock

TERRAFORM INFRASTRUCTURE (Full Production Setup):

Network Layer:
- Custom VPC (10.0.0.0/16)
- 6 subnets across 2 AZs:
  - Public: ALB, NAT Gateway (2 subnets)
  - Private: Application (2 subnets)
  - Private: Database (2 subnets)
- Internet Gateway
- NAT Gateway with Elastic IP
- Route Tables (public + private)
- VPC Flow Logs to CloudWatch

Application Layer:
- Application Load Balancer (HTTPS)
- Auto Scaling Group (2-8 instances)
- Launch Template with user data
- Target Group with health checks
- Security Groups (ALB, App, Database)
- CloudWatch alarms for scaling

Database Layer:
- RDS PostgreSQL (db.t3.medium)
- Multi-AZ deployment
- Automated backups (7 days)
- Encryption at rest
- DB Subnet Group
- Parameter group

Cache Layer:
- ElastiCache Redis (cache.t3.small)
- Multi-AZ
- Encryption in transit and at rest
- Subnet Group

Security:
- WAF Web ACL with managed rules
- AWS Secrets Manager for credentials
- KMS key for encryption
- IAM roles and policies

Monitoring:
- CloudWatch dashboards
- SNS alerts
- Route53 health checks

DOMAIN + SSL:
- Route53 hosted zone
- ACM certificate (auto-renew)
- DNS records

TERRAFORM STRUCTURE:
infrastructure/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── backend.tf
├── vpc.tf
├── subnets.tf
├── security_groups.tf
├── alb.tf
├── asg.tf
├── launch_template.tf
├── rds.tf
├── elasticache.tf
├── waf.tf
├── route53.tf
├── acm.tf
├── secrets.tf
├── monitoring.tf
├── user_data.sh
├── terraform.tfvars
├── Makefile
└── README.md

Project Files:
inventory-system/
├── backend/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
├── frontend/
├── infrastructure/        # Terraform files
├── scripts/
│   ├── deploy.sh
│   ├── rollback.sh
│   └── backup.sh
├── docker-compose.yml
└── Makefile

Provide complete Node.js application, all Terraform files, deployment scripts, and Makefile with common commands.
```

---

## Architecture

```
                        Internet
                           │
                    ┌──────▼──────┐
                    │  Route53     │
                    │  + ACM SSL   │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │     WAF     │
                    └──────┬──────┘
                           │
                    ┌──────▼──────┐
                    │     ALB     │
                    │  HTTPS:443  │
                    │  HTTP:80→443│
                    └──┬───────┬──┘
                       │       │
    ┌──────────────────▼┐     ┌▼──────────────────┐
    │  Private Subnet AZ-a   │  Private Subnet AZ-b │
    │  10.0.10.0/24          │  10.0.20.0/24          │
    │                        │                        │
    │  ┌──────┐ ┌──────┐   │  ┌──────┐ ┌──────┐   │
    │  │ App  │ │ App  │   │  │ App  │ │ App  │   │
    │  │ EC2  │ │ EC2  │   │  │ EC2  │ │ EC2  │   │
    │  └──────┘ └──────┘   │  └──────┘ └──────┘   │
    │  Auto Scaling: 2-8    │                        │
    └───────────┬────────────┘────────────┬────────────┘
                │                         │
    ┌───────────▼─────────────────────────▼────────────┐
    │  Private Subnets (Database tier)                  │
    │  10.0.100.0/24   │   10.0.200.0/24               │
    │                  │                                │
    │  ┌───────────────▼──────────────┐                │
    │  │     RDS PostgreSQL            │                │
    │  │     Multi-AZ (Primary+Standby)│                │
    │  │     db.t3.medium              │                │
    │  └──────────────────────────────┘                │
    │                                                   │
    │  ┌──────────────────────────────┐                │
    │  │     ElastiCache Redis        │                │
    │  │     Multi-AZ Cluster         │                │
    │  │     cache.t3.small           │                │
    │  └──────────────────────────────┘                │
    └───────────────────────────────────────────────────┘
```

---

## Terraform Files

### vpc.tf
```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "${var.project_name}-vpc"
  }
}

# Public Subnets
resource "aws_subnet" "public" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 1}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  map_public_ip_on_launch = true

  tags = {
    Name = "${var.project_name}-public-${count.index + 1}"
    Tier = "public"
  }
}

# Private Subnets (Application)
resource "aws_subnet" "private_app" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 10}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "${var.project_name}-private-app-${count.index + 1}"
    Tier = "private-app"
  }
}

# Private Subnets (Database)
resource "aws_subnet" "private_db" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.${count.index + 100}.0/24"
  availability_zone = data.aws_availability_zones.available.names[count.index]

  tags = {
    Name = "${var.project_name}-private-db-${count.index + 1}"
    Tier = "private-db"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags = { Name = "${var.project_name}-igw" }
}

# NAT Gateway
resource "aws_eip" "nat" {
  domain = "vpc"
  tags = { Name = "${var.project_name}-nat-eip" }
}

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id
  tags = { Name = "${var.project_name}-nat" }
}

# Route Tables
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
  tags = { Name = "${var.project_name}-public-rt" }
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }
  tags = { Name = "${var.project_name}-private-rt" }
}
```

### asg.tf
```hcl
resource "aws_autoscaling_group" "app" {
  name                = "${var.project_name}-asg"
  min_size            = 2
  max_size            = 8
  desired_capacity    = 2
  vpc_zone_identifier = aws_subnet.private_app[*].id
  target_group_arns   = [aws_lb_target_group.app.arn]
  health_check_type   = "ELB"
  health_check_grace_period = 300

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  tag {
    key                 = "Name"
    value               = "${var.project_name}-app"
    propagate_at_launch = true
  }
}

# CPU-based scaling
resource "aws_autoscaling_policy" "scale_up" {
  name                   = "${var.project_name}-scale-up"
  autoscaling_group_name = aws_autoscaling_group.app.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 70.0
  }
}

# Scale down at night (saves money)
resource "aws_autoscaling_schedule" "scale_down_night" {
  scheduled_action_name  = "${var.project_name}-scale-down"
  autoscaling_group_name = aws_autoscaling_group.app.name
  min_size               = 1
  max_size               = 8
  desired_capacity       = 1
  recurrence             = "0 22 * * *"  # 10 PM
}

resource "aws_autoscaling_schedule" "scale_up_morning" {
  scheduled_action_name  = "${var.project_name}-scale-up"
  autoscaling_group_name = aws_autoscaling_group.app.name
  min_size               = 2
  max_size               = 8
  desired_capacity       = 2
  recurrence             = "0 8 * * *"   # 8 AM
}
```

### rds.tf
```hcl
resource "aws_db_subnet_group" "main" {
  name       = "${var.project_name}-db-subnet"
  subnet_ids = aws_subnet.private_db[*].id
}

resource "aws_rds_cluster" "main" {
  cluster_identifier     = "${var.project_name}-db"
  engine                 = "aurora-postgresql"
  engine_version         = "15.4"
  database_name          = "inventory"
  master_username        = "admin"
  master_password        = aws_secretsmanager_secret_version.db_password.secret_string
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.database.id]
  storage_encrypted      = true
  backup_retention_period = 7
  skip_final_snapshot    = false
  final_snapshot_identifier = "${var.project_name}-final-snapshot"
}

resource "aws_rds_cluster_instance" "main" {
  count              = 2
  identifier         = "${var.project_name}-db-${count.index}"
  cluster_identifier = aws_rds_cluster.main.id
  instance_class     = "db.t3.medium"
  engine             = aws_rds_cluster.main.engine
  engine_version     = aws_rds_cluster.main.engine_version
}
```

### Makefile
```makefile
.PHONY: init plan apply destroy

init:
	cd infrastructure && terraform init

plan:
	cd infrastructure && terraform plan -var-file=terraform.tfvars

apply:
	cd infrastructure && terraform apply -var-file=terraform.tfvars -auto-approve

destroy:
	cd infrastructure && terraform destroy -var-file=terraform.tfvars -auto-approve

fmt:
	cd infrastructure && terraform fmt -recursive

validate:
	cd infrastructure && terraform validate

output:
	cd infrastructure && terraform output

ssh:
	ssh -i ~/.ssh/inventory-key.pem ubuntu@$(shell cd infrastructure && terraform output -raw public_ip)

logs:
	aws logs tail /aws/ec2/inventory-app --follow
```

---

## Verification Checklist
- [ ] `terraform init` initializes successfully
- [ ] All VPC resources created across 2 AZs
- [ ] ALB receiving traffic on HTTPS
- [ ] ASG maintaining 2 instances
- [ ] RDS Multi-AZ running and accessible
- [ ] ElastiCache Redis working
- [ ] WAF blocking malicious requests
- [ ] Route53 resolving domain
- [ ] ACM certificate valid
- [ ] Auto-scaling triggers on load
- [ ] Day/night scaling schedule working
- [ ] All application endpoints functional

---

## Cost Estimate
- VPC + NAT Gateway: ~$33/month
- ALB: ~$22/month
- EC2 2x t3.micro (ASG): ~$16/month
- RDS db.t3.medium Multi-AZ: ~$60/month
- ElastiCache cache.t3.small: ~$25/month
- WAF: ~$5-10/month
- Route53: ~$1/month
- CloudWatch: ~$5/month
- **Total: ~$170-180/month**
