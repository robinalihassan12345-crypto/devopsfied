# PROJECT 09: DevOps Pipeline Dashboard
## Kubernetes (k3s) on Single EC2 + Helm

---

## Project Prompt

```
Create a complete DevOps Pipeline Dashboard with Kubernetes and Helm:

BACKEND:
- Go (Golang) API server
- PostgreSQL (deployed in K8s)
- Redis (deployed in K8s)
- WebSocket for live updates

FEATURES:
- Dashboard showing:
  - GitHub repository statuses
  - Build pipeline history
  - Deployment status across environments
  - Infrastructure health metrics
  - Alert history
- Webhook receiver for GitHub events
- Docker image registry viewer
- Log viewer (tail from pods)
- Infrastructure cost estimates
- User authentication (basic auth + OAuth)

ENDPOINTS:
- GET /api/dashboard - Dashboard data
- GET /api/pipelines - List pipelines
- GET /api/pipelines/:id - Pipeline details
- GET /api/pipelines/:id/stages - Stage details
- GET /api/pipelines/:id/logs - Live logs (WebSocket)
- POST /api/webhooks/github - GitHub webhook
- GET /api/registry/images - Docker images
- GET /api/infra/cost - Cost estimate
- GET /health - Health check

KUBERNETES SETUP:
- k3s on single EC2 instance (lightweight K8s)
- Helm 3 for package management
- Nginx Ingress Controller
- Cert-Manager for TLS
- Metrics Server for HPA
- Persistent Volumes for stateful apps

HELM CHARTS:
Create custom Helm charts for:

1. backend (Go API)
   - Deployment
   - Service
   - Ingress
   - ConfigMap
   - Secret
   - HPA (Horizontal Pod Autoscaler)
   - ServiceAccount

2. postgresql (Bitnami chart)
   - PersistentVolumeClaim
   - StatefulSet

3. redis (Bitnami chart)

4. monitoring
   - Prometheus
   - Grafana

KUBERNETES MANIFESTS:
k8s/
├── charts/
│   ├── backend/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       ├── ingress.yaml
│   │       ├── hpa.yaml
│   │       ├── configmap.yaml
│   │       ├── secret.yaml
│   │       ├── serviceaccount.yaml
│   │       └── _helpers.tpl
├── namespaces/
│   ├── dev.yaml
│   ├── staging.yaml
│   └── production.yaml
├── infrastructure/
│   ├── nginx-ingress.yaml
│   ├── cert-manager.yaml
│   └── metrics-server.yaml
└── deploy.sh

EC2 SETUP:
- Ubuntu 22.04 t3.large (4GB RAM minimum)
- k3s installed via script
- Helm repos configured
- kubectl configured
- Ingress controller deployed
- Monitoring stack deployed

PROJECT STRUCTURE:
devops-dashboard/
├── backend/
│   ├── main.go
│   ├── go.mod
│   ├── handlers/
│   ├── models/
│   └── Dockerfile
├── frontend/
├── k8s/
│   ├── charts/
│   ├── namespaces/
│   └── infrastructure/
├── helmfile.yaml (optional)
├── docker-compose.yml (for local dev)
└── deploy.sh

Provide complete Go application, all Helm charts, K8s manifests, and deployment script.
```

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    EC2 Instance (t3.large)                       │
│                    Ubuntu 22.04 + k3s                            │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                   Kubernetes Cluster                        │  │
│  │                                                            │  │
│  │  ┌──────────────────────────────────────────────────────┐  │  │
│  │  │  ingress-nginx (LoadBalancer)                        │  │  │
│  │  │  Port 80/443 → Routes to services                    │  │  │
│  │  └──────────────────────────────────────────────────────┘  │  │
│  │                                                            │  │
│  │  ┌────────────────────┐  ┌──────────────────────────────┐  │  │
│  │  │  Namespace: prod   │  │  Namespace: monitoring       │  │  │
│  │  │                    │  │                              │  │  │
│  │  │  ┌──────────────┐ │  │  ┌────────────────────────┐  │  │  │
│  │  │  │   Backend    │ │  │  │  Prometheus             │  │  │  │
│  │  │  │   (3 pods)   │ │  │  │  (scrape metrics)       │  │  │  │
│  │  │  │   HPA: 3-10  │ │  │  └────────────────────────┘  │  │  │
│  │  │  └──────────────┘ │  │                              │  │  │
│  │  │                    │  │  ┌────────────────────────┐  │  │  │
│  │  │  ┌──────────────┐ │  │  │  Grafana                │  │  │  │
│  │  │  │  PostgreSQL  │ │  │  │  (dashboards)           │  │  │  │
│  │  │  │  (StatefulSet)│ │  │  └────────────────────────┘  │  │  │
│  │  │  └──────────────┘ │  │                              │  │  │
│  │  │                    │  └──────────────────────────────┘  │  │
│  │  │  ┌──────────────┐ │                                    │  │
│  │  │  │    Redis     │ │  ┌──────────────────────────────┐  │  │
│  │  │  │  (StatefulSet)│ │  │  Namespace: cert-manager    │  │  │
│  │  │  └──────────────┘ │  │  ┌────────────────────────┐  │  │  │
│  │  │                    │  │  │  cert-manager           │  │  │  │
│  │  └────────────────────┘  │  │  (Let's Encrypt TLS)    │  │  │  │
│  │                          │  └────────────────────────┘  │  │  │
│  │                          └──────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  Persistent Volumes (local-path or EBS)                    │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Step-by-Step Implementation

### Step 1: EC2 Setup
```bash
# Launch t3.large Ubuntu 22.04 instance
# Security Group: 22, 80, 443

ssh -i key.pem ubuntu@<IP>

# Install k3s
curl -sfL https://get.k3s.io | sh -

# Copy kubeconfig
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chmod 600 ~/.kube/config

# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
kubectl get nodes
helm version
```

### Step 2: Install Infrastructure
```bash
# Nginx Ingress Controller
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.service.type=LoadBalancer

# Cert-Manager
helm repo add jetstack https://charts.jetstack.io

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set installCRDs=true

# Metrics Server (for HPA)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Prometheus + Grafana
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set grafana.adminPassword=admin123
```

### Step 3: Create Backend Helm Chart
```yaml
# Chart.yaml
apiVersion: v2
name: devops-dashboard
description: DevOps Pipeline Dashboard
version: 1.0.0
appVersion: "1.0.0"
dependencies:
  - name: postgresql
    version: "12.x.x"
    repository: https://charts.bitnami.com/bitnami
  - name: redis
    version: "17.x.x"
    repository: https://charts.bitnami.com/bitnami
```

### Step 4: Backend values.yaml
```yaml
replicaCount: 3

image:
  repository: yourusername/devops-dashboard
  tag: latest
  pullPolicy: Always

service:
  type: ClusterIP
  port: 8080

ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: dashboard.yourdomain.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: dashboard-tls
      hosts:
        - dashboard.yourdomain.com

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

postgresql:
  auth:
    postgresPassword: "secure-password"
    database: "devops_dashboard"

redis:
  auth:
    enabled: true
    password: "redis-password"
```

### Step 5: Deploy Application
```bash
# Create namespaces
kubectl create namespace production
kubectl create namespace monitoring

# Deploy app
cd k8s/charts/backend
helm upgrade --install devops-dashboard . \
  --namespace production \
  --values values.yaml

# Check status
kubectl get pods -n production
kubectl get ingress -n production
kubectl get hpa -n production
```

### Step 6: Monitoring Access
```bash
# Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80

# Prometheus
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090
```

---

## Helm Commands Reference
```bash
# Install
helm install release-name chart/

# Upgrade
helm upgrade release-name chart/

# Rollback
helm rollback release-name [REVISION]

# List releases
helm list -A

# Uninstall
helm uninstall release-name

# Show values
helm show values chart/

# Dependency update
helm dependency update chart/
```

---

## Verification Checklist
- [ ] k3s running on EC2
- [ ] kubectl can reach cluster
- [ ] Nginx Ingress Controller running
- [ ] Cert-Manager issuing certificates
- [ ] Metrics Server providing metrics
- [ ] Prometheus scraping metrics
- [ ] Grafana dashboards accessible
- [ ] Backend pods running (3+ replicas)
- [ ] HPA scaling on load
- [ ] PostgreSQL persistent storage working
- [ ] Redis working
- [ ] Ingress routing traffic
- [ ] All API endpoints functional

---

## Cost Estimate
- EC2 t3.large: ~$28/month
- EBS 30GB: ~$3/month
- **Total: ~$31/month**
