# PROJECT 01: Task Manager API
## Basic EC2 Deployment with Nginx and SQLite

---

## Project Prompt

```
Create a complete Task Manager REST API project with the following requirements:

BACKEND:
- Python Flask API with SQLite database
- CRUD operations for tasks (Create, Read, Update, Delete)
- Each task has: id, title, description, status (pending/in_progress/completed), created_at, updated_at
- Input validation and proper error handling
- JSON responses for all endpoints
- CORS enabled
- Health check endpoint at /health

ENDPOINTS:
- GET /api/tasks - List all tasks
- GET /api/tasks/<id> - Get single task
- POST /api/tasks - Create task
- PUT /api/tasks/<id> - Update task
- DELETE /api/tasks/<id> - Delete task
- GET /health - Health check

FRONTEND:
- Simple HTML/CSS/JavaScript dashboard at /
- Show all tasks in a table
- Form to add new tasks
- Edit and delete buttons on each task
- Responsive design
- Show task status with colored badges

DEPLOYMENT REQUIREMENTS:
- Deploy on a single Ubuntu EC2 instance (t3.micro)
- Install and configure Nginx as reverse proxy
- Run Flask with Gunicorn
- Use systemd to manage the Flask application
- Nginx serves frontend static files and proxies /api to Flask
- SQLite database persists on the instance

PROJECT STRUCTURE:
task-manager/
├── app.py
├── requirements.txt
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
├── init_db.py
├── taskmanager.service
└── nginx.conf

Provide the complete project code, deployment script, and step-by-step AWS setup instructions.
```

---

## Architecture

```
┌─────────────────────────────────────────┐
│              AWS EC2 (t3.micro)          │
│              Ubuntu 22.04 LTS           │
│                                         │
│  ┌─────────────┐    ┌───────────────┐  │
│  │    Nginx     │───▶│  Gunicorn +   │  │
│  │   :80/:443   │    │  Flask App    │  │
│  │             │    │   :5000       │  │
│  │  Static Files│    │               │  │
│  │  /var/www/  │    │  ┌─────────┐  │  │
│  └─────────────┘    │  │ SQLite  │  │  │
│                     │  │  .db    │  │  │
│                     │  └─────────┘  │  │
│                     └───────────────┘  │
└─────────────────────────────────────────┘
          │
          │ Port 80
          ▼
     Internet Users
```

---

## Step-by-Step Implementation

### Step 1: Launch EC2 Instance
1. AWS Console → EC2 → Launch Instance
2. Name: `task-manager-server`
3. AMI: Ubuntu 22.04 LTS
4. Instance type: t3.micro
5. Key pair: Create new or use existing
6. Security Group:
   - SSH (22) - Your IP
   - HTTP (80) - 0.0.0.0/0
   - HTTPS (443) - 0.0.0.0/0
7. Storage: 20 GB gp3
8. Launch instance

### Step 2: Connect and Setup
```bash
# SSH into instance
ssh -i your-key.pem ubuntu@<PUBLIC_IP>

# Update system
sudo apt update && sudo apt upgrade -y

# Install dependencies
sudo apt install -y python3 python3-pip python3-venv nginx git
```

### Step 3: Create Project
```bash
# Create project directory
sudo mkdir -p /var/www/task-manager
cd /var/www/task-manager

# Create virtual environment
sudo python3 -m venv venv
source venv/bin/activate

# Install Python dependencies
pip install flask gunicorn
```

### Step 4: Application Files
Create each file as specified in the project structure. The Flask app runs on port 5000, Gunicorn serves it, and Nginx reverse-proxies requests.

### Step 5: Configure Systemd Service
```bash
# Create service file
sudo nano /etc/systemd/system/taskmanager.service

# Content:
# [Unit]
# Description=Task Manager Flask App
# After=network.target
#
# [Service]
# User=www-data
# Group=www-data
# WorkingDirectory=/var/www/task-manager
# ExecStart=/var/www/task-manager/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:5000 app:app
# Restart=always
#
# [Install]
# WantedBy=multi-user.target

sudo systemctl daemon-reload
sudo systemctl enable taskmanager
sudo systemctl start taskmanager
```

### Step 6: Configure Nginx
```bash
sudo nano /etc/nginx/sites-available/task-manager

# Server block:
# server {
#     listen 80;
#     server_name _;
#
#     location / {
#         root /var/www/task-manager/static;
#         index index.html;
#         try_files $uri $uri/ /index.html;
#     }
#
#     location /api/ {
#         proxy_pass http://127.0.0.1:5000;
#         proxy_set_header Host $host;
#         proxy_set_header X-Real-IP $remote_addr;
#     }
#
#     location /health {
#         proxy_pass http://127.0.0.1:5000;
#     }
# }

sudo ln -s /etc/nginx/sites-available/task-manager /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx
```

### Step 7: Initialize Database
```bash
cd /var/www/task-manager
source venv/bin/activate
python init_db.py
```

---

## Verification Checklist
- [ ] EC2 instance is running
- [ ] Nginx is serving on port 80
- [ ] Frontend loads at `http://<EC2_IP>`
- [ ] API responds at `http://<EC2_IP>/api/tasks`
- [ ] Can create, read, update, delete tasks
- [ ] Health check returns OK at `/health`
- [ ] systemd service auto-starts on reboot
- [ ] SQLite database persists after restart

---

## Cost Estimate
- EC2 t3.micro: ~$8/month (or free tier)
- EBS 20GB: ~$2/month
- **Total: ~$10/month**
