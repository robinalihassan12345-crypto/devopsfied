# DevOps Mastery: 10-Project Learning Path

## Overview
Complete DevOps mastery through 10 progressively complex projects. Starting from a basic web app deployment on a single EC2 instance, advancing to full Kubernetes orchestration with Helm, Terraform, CI/CD, WAF, CDN, and multi-AZ infrastructure.

---

## Learning Progression

| # | Project | Focus | Difficulty |
|---|---------|-------|------------|
| 1 | Task Manager API | Basic EC2 + Nginx + SQLite | Beginner |
| 2 | Blog Platform | Docker + Docker Compose | Beginner |
| 3 | E-Commerce API | GitHub Actions CI/CD + Docker Hub | Intermediate |
| 4 | Real-time Chat App | Custom VPC + ALB + Auto Scaling | Intermediate |
| 5 | Social Media API | RDS + Route53 + WAF + CloudFront | Intermediate |
| 6 | Project Management Tool | ECS Fargate Deployment | Advanced |
| 7 | Weather Dashboard | Terraform: Single EC2 + Nginx + Scripted Deploy | Advanced |
| 8 | Inventory System | Terraform: ALB + ASG + RDS + Full Infra | Advanced |
| 9 | DevOps Pipeline Dashboard | Kubernetes (k3s) on Single EC2 + Helm | Expert |
| 10 | Multi-Service Platform | Full Stack: K8s + Helm + Terraform + CI/CD + Production | Expert |

---

## Skills Matrix

```
Project  1  2  3  4  5  6  7  8  9  10
-------- -- -- -- -- -- -- -- -- -- --
AWS EC2    X  X  X  X  X  X  X  X  X  X
Nginx      X  X  X  X  X  X  X  X  X  X
Docker        X  X  X  X  X  X  X  X  X
Compose       X  X        X  X     X  X
GitHub Act.      X  X  X  X  X  X  X  X
Docker Hub       X  X  X  X  X  X  X  X
VPC               X  X  X  X     X  X  X
ALB               X  X  X  X     X  X  X
Auto Scaling           X  X  X     X  X  X
Route53                 X  X  X     X  X  X
RDS                     X  X  X     X  X  X
WAF                     X  X  X     X  X  X
CloudFront              X  X  X     X  X  X
ECS                         X  X     X  X  X
Terraform                               X  X  X
Helm                                        X  X
Kubernetes                                  X  X  X
```

---

## File Structure
```
devops-mastery-projects/
├── README.md                          # This file
├── PROJECT-01-task-manager.md
├── PROJECT-02-blog-platform.md
├── PROJECT-03-ecommerce-api.md
├── PROJECT-04-chat-app.md
├── PROJECT-05-social-media-api.md
├── PROJECT-06-project-management.md
├── PROJECT-07-weather-dashboard.md
├── PROJECT-08-inventory-system.md
├── PROJECT-09-devops-dashboard.md
└── PROJECT-10-multi-service-platform.md
```

---

## How to Use
1. Start with Project 01 and work sequentially
2. Each project document contains:
   - Full project prompt (ready to copy-paste into AI)
   - Architecture diagram
   - Step-by-step implementation guide
   - Deployment instructions
   - Verification checklist
3. Complete each project fully before moving to the next
4. Each project builds on skills from previous ones

---

## Prerequisites
- AWS Account (Free Tier eligible)
- GitHub Account
- Docker Hub Account
- Domain name (optional, can use nip.io for testing)
- Basic command line knowledge
- Text editor / IDE
