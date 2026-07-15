# PROJECT 03: E-Commerce API
## GitHub Actions CI/CD + Docker Hub

---

## Project Prompt

```
Create a complete E-Commerce REST API with CI/CD pipeline:

BACKEND:
- Python FastAPI application
- PostgreSQL database
- JWT Authentication
- Product catalog with categories
- Shopping cart
- Order management
- Inventory tracking

ENDPOINTS:
Auth:
- POST /api/v1/auth/register
- POST /api/v1/auth/login
- GET /api/v1/auth/profile

Products:
- GET /api/v1/products - List (with search, filter, pagination)
- GET /api/v1/products/{id} - Get product
- POST /api/v1/products - Create (admin)
- PUT /api/v1/products/{id} - Update (admin)
- DELETE /api/v1/products/{id} - Delete (admin)
- GET /api/v1/categories - List categories

Cart:
- GET /api/v1/cart - Get user cart
- POST /api/v1/cart/items - Add to cart
- PUT /api/v1/cart/items/{id} - Update quantity
- DELETE /api/v1/cart/items/{id} - Remove from cart

Orders:
- POST /api/v1/orders/checkout - Create order from cart
- GET /api/v1/orders - User's orders
- GET /api/v1/orders/{id} - Order details
- PUT /api/v1/orders/{id}/status - Update status (admin)

TESTING:
- pytest for unit tests
- Test coverage for all endpoints
- Test database isolation

DOCKER:
- Multi-stage Dockerfile (builder + production)
- .dockerignore optimized
- docker-compose.yml for local development
- docker-compose.prod.yml for production
- Health check endpoints

CI/CD with GitHub Actions:
- Trigger on push to main and PRs
- Jobs:
  1. lint: flake8 + black check
  2. test: pytest with PostgreSQL service container
  3. build: Build Docker image
  4. push: Push to Docker Hub (only on main)
- Secrets management for Docker Hub credentials
- Image tagging: latest + git SHA
- Caching for faster builds

DEPLOYMENT:
- EC2 instance with Docker installed
- Pull image from Docker Hub
- docker-compose.prod.yml deployment
- Auto-deploy script triggered by webhook or cron

PROJECT STRUCTURE:
ecommerce-api/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models/
│   ├── schemas/
│   ├── routes/
│   ├── middleware/
│   └── utils/
├── tests/
│   ├── conftest.py
│   ├── test_auth.py
│   ├── test_products.py
│   ├── test_cart.py
│   └── test_orders.py
├── alembic/
├── requirements.txt
├── requirements-dev.txt
├── Dockerfile
├── docker-compose.yml
├── docker-compose.prod.yml
├── .dockerignore
├── .github/
│   └── workflows/
│       └── ci-cd.yml
├── pytest.ini
└── README.md

Provide complete code, GitHub Actions workflow, Docker Hub push setup, and EC2 deployment script.
```

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        GitHub Repository                        │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │                  GitHub Actions CI/CD                       │ │
│  │                                                            │ │
│  │  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐                  │ │
│  │  │ Lint │─▶│ Test │─▶│Build │─▶│ Push │                  │ │
│  │  │      │  │(PG)  │  │      │  │Docker│                  │ │
│  │  │flake8│  │pytest│  │Build │  │ Hub  │                  │ │
│  │  │black │  │      │  │image │  │      │                  │ │
│  │  └──────┘  └──────┘  └──────┘  └──┬───┘                  │ │
│  └────────────────────────────────────│───────────────────────┘ │
└───────────────────────────────────────│─────────────────────────┘
                                        │
                                        ▼
                              ┌──────────────────┐
                              │   Docker Hub     │
                              │  ecommerce-api   │
                              │  :latest         │
                              │  :abc1234        │
                              └────────┬─────────┘
                                       │ docker pull
                                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                        EC2 Instance                             │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │               Docker Compose Production                     │ │
│  │                                                            │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐               │ │
│  │  │  Nginx   │─▶│   App    │─▶│ Postgres │               │ │
│  │  │  :80/443 │  │  :8000   │  │  :5432   │               │ │
│  │  └──────────┘  └──────────┘  └──────────┘               │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## GitHub Actions Workflow

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  DOCKER_HUB_REPO: ${{ secrets.DOCKER_HUB_USERNAME }}/ecommerce-api

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install flake8 black
      - run: black --check app/ tests/
      - run: flake8 app/ tests/

  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_USER: testuser
          POSTGRES_PASSWORD: testpass
          POSTGRES_DB: testdb
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: pytest --cov=app --cov-report=xml
        env:
          DATABASE_URL: postgresql://testuser:testpass@localhost:5432/testdb
      - uses: codecov/codecov-action@v3

  build-and-push:
    needs: [lint, test]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_HUB_USERNAME }}
          password: ${{ secrets.DOCKER_HUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ env.DOCKER_HUB_REPO }}:latest
            ${{ env.DOCKER_HUB_REPO }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

---

## Deployment Script

```bash
#!/bin/bash
# deploy.sh - Run on EC2 instance

set -e

REPO="yourusername/ecommerce-api"
COMPOSE_FILE="docker-compose.prod.yml"

echo "Pulling latest image..."
docker compose -f $COMPOSE_FILE pull

echo "Stopping old containers..."
docker compose -f $COMPOSE_FILE down

echo "Starting new containers..."
docker compose -f $COMPOSE_FILE up -d

echo "Running migrations..."
docker compose -f $COMPOSE_FILE exec -T app alembic upgrade head

echo "Cleaning old images..."
docker image prune -f

echo "Deployment complete!"
docker compose -f $COMPOSE_FILE ps
```

---

## Verification Checklist
- [ ] GitHub Actions pipeline passes on push
- [ ] Tests run with PostgreSQL service container
- [ ] Docker image builds successfully
- [ ] Image pushes to Docker Hub with correct tags
- [ ] EC2 can pull image from Docker Hub
- [ ] Production containers running correctly
- [ ] API endpoints working in production
- [ ] Auto-deploy script works

---

## GitHub Secrets Required
- `DOCKER_HUB_USERNAME`: Docker Hub username
- `DOCKER_HUB_TOKEN`: Docker Hub access token (not password)

---

## Cost Estimate
- EC2 t3.micro: ~$8/month
- EBS 20GB: ~$2/month
- **Total: ~$10/month**
