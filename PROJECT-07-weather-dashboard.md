# PROJECT 07: Weather Dashboard
## Terraform: Single EC2 + Nginx + Scripted Deploy

---

## Project Prompt

```
Create a complete Weather Dashboard with Terraform for infrastructure:

BACKEND:
- Python Flask API
- SQLite database
- OpenWeatherMap API integration
- Caching with Redis

FEATURES:
- Search weather by city
- 5-day forecast
- Weather alerts
- Saved locations (user accounts)
- Current conditions display
- Historical weather data
- Charts and graphs
- Responsive design

ENDPOINTS:
- GET /api/weather/current?q=<city>
- GET /api/weather/forecast?q=<city>&days=5
- GET /api/weather/alerts?q=<city>
- POST /api/locations - Save location
- GET /api/locations - List saved locations
- DELETE /api/locations/<id>

TERRAFORM INFRASTRUCTURE:
Single EC2 with everything on one instance:

- AWS Provider configuration
- VPC (default or new)
- Security Group (SSH, HTTP, HTTPS)
- EC2 Instance (Ubuntu 22.04, t3.micro)
- Elastic IP
- Key Pair
- User Data script for automatic setup
- S3 bucket for Terraform state
- DynamoDB table for state locking

TERRAFORM FILES:
terraform/
├── main.tf           # Provider, backend, resources
├── variables.tf      # Input variables
├── outputs.tf        # Output values
├── user_data.sh      # EC2 bootstrap script
├── security_groups.tf
├── ec2.tf
├── s3.tf             # State bucket
└── terraform.tfvars  # Variable values

FEATURES:
- `terraform init` initializes everything
- `terraform plan` shows what will be created
- `terraform apply` creates all infrastructure + deploys app
- User data script auto-installs everything on first boot
- `terraform destroy` cleans up everything
- State stored in S3 with DynamoDB locking

PROJECT STRUCTURE:
weather-dashboard/
├── app.py
├── requirements.txt
├── static/
│   ├── index.html
│   ├── style.css
│   └── app.js
├── templates/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── security_groups.tf
│   ├── ec2.tf
│   ├── s3.tf
│   └── user_data.sh
└── README.md

Provide complete Flask application, frontend, all Terraform files, and deployment script. Include a deploy.sh that runs terraform init/plan/apply.
```

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Terraform Managed                         │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  S3 Bucket (State)  +  DynamoDB Table (Locking)     │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                  EC2 Instance                         │  │
│  │                  Ubuntu 22.04                         │  │
│  │                  t3.micro                              │  │
│  │                  Elastic IP                           │  │
│  │                                                       │  │
│  │  ┌──────────┐  ┌──────────┐  ┌───────────────────┐  │  │
│  │  │  Nginx   │─▶│  Flask   │─▶│  SQLite / Redis   │  │  │
│  │  │  :80/443 │  │  :5000   │  │  (local)          │  │  │
│  │  └──────────┘  └──────────┘  └───────────────────┘  │  │
│  │                                                       │  │
│  │  Auto-configured via User Data Script                │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  Security Group:                                            │
│  - Port 22: Your IP only                                   │
│  - Port 80: 0.0.0.0/0                                     │
│  - Port 443: 0.0.0.0/0                                    │
└─────────────────────────────────────────────────────────────┘

Terraform Commands:
$ terraform init     → Download providers, init state backend
$ terraform plan     → Preview all resources
$ terraform apply    → Create everything + deploy app
$ terraform destroy  → Tear down everything
```

---

## Terraform Configuration

### main.tf
```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  backend "s3" {
    bucket         = "weather-dashboard-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}

provider "aws" {
  region = var.aws_region
}
```

### variables.tf
```hcl
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "key_name" {
  description = "SSH key pair name"
  type        = string
}

variable "my_ip" {
  description = "Your IP for SSH access"
  type        = string
}

variable "openweather_api_key" {
  description = "OpenWeatherMap API key"
  type        = string
  sensitive   = true
}
```

### ec2.tf
```hcl
resource "aws_instance" "app" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  key_name               = aws_key_pair.deployer.key_name
  vpc_security_group_ids = [aws_security_group.app_sg.id]
  subnet_id              = aws_subnet.main.id

  root_block_device {
    volume_size = 20
    volume_type = "gp3"
    encrypted   = true
  }

  user_data = templatefile("${path.module}/user_data.sh", {
    openweather_api_key = var.openweather_api_key
  })

  tags = {
    Name        = "weather-dashboard"
    Environment = "production"
  }
}

resource "aws_eip" "app" {
  instance = aws_instance.app.id
  domain   = "vpc"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}
```

### user_data.sh
```bash
#!/bin/bash
set -e

# Update system
apt update && apt upgrade -y

# Install Docker, Python, Nginx, Redis
apt install -y docker.io docker-compose python3 python3-pip python3-venv nginx redis-server

# Setup app
mkdir -p /var/www/weather-dashboard
cd /var/www/weather-dashboard

# Clone or copy app files
# ... (from S3 or Git)

# Setup Python environment
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Configure environment
cat > .env << EOF
OPENWEATHER_API_KEY=${openweather_api_key}
FLASK_ENV=production
SECRET_KEY=$(openssl rand -hex 32)
EOF

# Initialize database
python init_db.py

# Configure Gunicorn + Systemd
# ... (create service file)

# Configure Nginx
# ... (create server block)

# Start services
systemctl enable redis-server
systemctl start redis-server
systemctl daemon-reload
systemctl enable weather-dashboard
systemctl start weather-dashboard
systemctl enable nginx
systemctl restart nginx
```

### deploy.sh
```bash
#!/bin/bash
# deploy.sh - One command to provision and deploy

set -e

echo "=== Weather Dashboard Deployment ==="

echo "1. Initializing Terraform..."
cd terraform
terraform init

echo "2. Planning infrastructure..."
terraform plan -var-file=terraform.tfvars -out=tfplan

echo "3. Applying infrastructure..."
echo "This will create an EC2 instance and deploy the application."
read -p "Continue? (yes/no): " confirm
if [ "$confirm" != "yes" ]; then
  echo "Aborted."
  exit 1
fi

terraform apply tfplan

echo ""
echo "=== Deployment Complete ==="
echo "Public IP: $(terraform output -raw public_ip)"
echo "URL: http://$(terraform output -raw public_ip)"
echo ""
echo "SSH: ssh -i $(terraform output -raw key_name).pem ubuntu@$(terraform output -raw public_ip)"
```

---

## Outputs
```hcl
output "public_ip" {
  description = "Public IP of the EC2 instance"
  value       = aws_eip.app.public_ip
}

output "public_dns" {
  description = "Public DNS of the EC2 instance"
  value       = aws_instance.app.public_dns
}

output "website_url" {
  description = "URL of the website"
  value       = "http://${aws_eip.app.public_ip}"
}
```

---

## Verification Checklist
- [ ] `terraform init` succeeds
- [ ] `terraform plan` shows correct resources
- [ ] `terraform apply` creates EC2 + deploys app
- [ ] App accessible via public IP
- [ ] Weather search works
- [ ] `terraform state list` shows all resources
- [ ] `terraform destroy` cleans up everything
- [ ] S3 state backend working

---

## Cost Estimate
- EC2 t3.micro: ~$8/month
- EBS 20GB: ~$2/month
- Elastic IP: ~$4/month (if not attached to running instance)
- S3 (state): < $1/month
- DynamoDB: < $1/month
- **Total: ~$15/month**
