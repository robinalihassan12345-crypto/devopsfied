# PROJECT 02: Blog Platform
## Docker + Docker Compose Deployment

---

## Project Prompt

```
Create a complete Blog Platform with the following requirements:

BACKEND:
- Node.js Express API
- PostgreSQL database (via Docker)
- JWT authentication (register/login)
- Blog posts with CRUD operations
- Comments on posts
- User profiles

DATABASE SCHEMA:
- users: id, username, email, password_hash, avatar_url, created_at
- posts: id, title, content, excerpt, author_id, published, created_at, updated_at
- comments: id, content, post_id, author_id, created_at

ENDPOINTS:
Auth:
- POST /api/auth/register - Register user
- POST /api/auth/login - Login user
- GET /api/auth/me - Get current user

Posts:
- GET /api/posts - List posts (public)
- GET /api/posts/:id - Get single post
- POST /api/posts - Create post (auth required)
- PUT /api/posts/:id - Update post (owner only)
- DELETE /api/posts/:id - Delete post (owner only)

Comments:
- GET /api/posts/:id/comments - List comments for post
- POST /api/posts/:id/comments - Add comment (auth required)
- DELETE /api/comments/:id - Delete comment (owner only)

FRONTEND:
- EJS or static HTML with JavaScript
- Home page showing latest posts
- Single post page with comments
- Login/Register pages
- Dashboard to manage own posts
- Responsive design

DOCKER REQUIREMENTS:
- Dockerfile for Node.js app (multi-stage build)
- docker-compose.yml with:
  - App service (Node.js)
  - PostgreSQL service
  - Nginx service (reverse proxy)
- .dockerignore file
- Volume for PostgreSQL data persistence
- Environment variables via .env file
- Health checks for all services

NGINX CONFIGURATION:
- Reverse proxy to Node.js app on port 3000
- Serve static frontend files
- Rate limiting configured
- Gzip compression enabled

PROJECT STRUCTURE:
blog-platform/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── middleware/
│   │   ├── models/
│   │   └── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── frontend/
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── pages/
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── .env.example
└── README.md

Provide complete code for all files, Docker configuration, and deployment instructions for EC2.
```

---

## Architecture

```
┌──────────────────────────────────────────────────┐
│                   EC2 Instance                    │
│                   Ubuntu 22.04                    │
│                                                  │
│  ┌────────────────────────────────────────────┐  │
│  │           Docker Compose Stack             │  │
│  │                                            │  │
│  │  ┌──────────┐  ┌──────────┐  ┌─────────┐ │  │
│  │  │  Nginx   │─▶│  Node.js │─▶│ Postgres │ │  │
│  │  │  :80     │  │  :3000   │  │  :5432   │ │  │
│  │  │          │  │  Express │  │          │ │  │
│  │  │ Static + │  │  API     │  │ Volume   │ │  │
│  │  │ Proxy    │  │          │  │ mounted  │ │  │
│  │  └──────────┘  └──────────┘  └─────────┘ │  │
│  │                                            │  │
│  │  ┌──────────────────────────────────────┐  │  │
│  │  │  Docker Volumes: pgdata              │  │  │
│  │  └──────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
              │
              ▼
         Internet
```

---

## Step-by-Step Implementation

### Step 1: EC2 Setup
```bash
# Launch t3.micro Ubuntu 22.04 instance
# Security Group: 22 (SSH), 80 (HTTP)

ssh -i key.pem ubuntu@<IP>

# Install Docker
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo usermod -aG docker ubuntu
newgrp docker
```

### Step 2: Project Structure
```bash
mkdir -p /home/ubuntu/blog-platform/{backend,frontend,nginx}
cd /home/ubuntu/blog-platform
```

### Step 3: Docker Compose File
Key configuration:
- `app` service: Node.js with build context
- `db` service: PostgreSQL 15 with volume
- `nginx` service: Reverse proxy on port 80
- Network: `blog-network` (bridge)
- Volume: `pgdata` for database persistence
- Depends_on with health checks

### Step 4: Multi-Stage Dockerfile
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Stage 2: Production
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["node", "src/app.js"]
```

### Step 5: Nginx Configuration
```nginx
upstream blog_api {
    server app:3000;
}

server {
    listen 80;
    server_name _;

    # Gzip
    gzip on;
    gzip_types text/plain application/json application/javascript text/css;

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    # Frontend
    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    # API
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://blog_api;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Step 6: Environment Configuration
```bash
# .env file
POSTGRES_USER=bloguser
POSTGRES_PASSWORD=securepassword123
POSTGRES_DB=blogdb
JWT_SECRET=your-super-secret-jwt-key
NODE_ENV=production
```

### Step 7: Build and Deploy
```bash
cd /home/ubuntu/blog-platform
docker compose up -d --build
docker compose ps
docker compose logs -f
```

### Step 8: Initialize Database
```bash
docker compose exec app node src/init-db.js
```

---

## Docker Commands Reference
```bash
# Start all services
docker compose up -d

# View logs
docker compose logs -f app
docker compose logs -f db

# Stop all services
docker compose down

# Stop and remove volumes
docker compose down -v

# Rebuild
docker compose up -d --build

# Execute command in container
docker compose exec app sh

# Database backup
docker compose exec db pg_dump -U bloguser blogdb > backup.sql

# Database restore
cat backup.sql | docker compose exec -T db psql -U bloguser blogdb
```

---

## Verification Checklist
- [ ] All 3 containers running (nginx, app, db)
- [ ] Frontend loads at `http://<EC2_IP>`
- [ ] Can register and login
- [ ] Can create, edit, delete posts
- [ ] Comments work correctly
- [ ] Database persists after `docker compose down/up`
- [ ] Nginx reverse proxy working
- [ ] Health checks passing

---

## Cost Estimate
- EC2 t3.micro: ~$8/month
- EBS 20GB: ~$2/month
- **Total: ~$10/month**
