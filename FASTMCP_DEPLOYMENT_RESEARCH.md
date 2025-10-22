# FastMCP Deployment Research

## Overview

FastMCP is a Python framework for building Model Context Protocol (MCP) servers. It supports multiple deployment scenarios from local development to global scale production environments.

## Installation

FastMCP recommends using `uv` for installation:

```bash
uv pip install fastmcp
```

Alternatively, you can use pip:

```bash
pip install fastmcp
```

## Transport Protocols

FastMCP supports three main transport protocols:

### 1. STDIO (Standard Input/Output)

**Use Case**: Local development, command-line tools, desktop applications (e.g., Claude Desktop)

**Default Configuration**:
```python
from fastmcp import FastMCP

mcp = FastMCP("My Server")

if __name__ == "__main__":
    mcp.run()  # Uses STDIO by default
```

**Command Line**:
```bash
fastmcp run server.py
```

### 2. HTTP Transport (Recommended for Production)

**Use Case**: Network access, serving multiple clients, remote deployments

**Server Configuration**:
```python
from fastmcp import FastMCP

mcp = FastMCP("My App", host="localhost", port=8000)

if __name__ == "__main__":
    mcp.run(transport="http", host="0.0.0.0", port=8000)
```

**Client Configuration**:
```python
from fastmcp.client.transports import StreamableHttpTransport
from fastmcp import Client

# Basic connection
transport = StreamableHttpTransport(url="https://api.example.com/mcp")
client = Client(transport)

# With authentication headers
transport = StreamableHttpTransport(
    url="https://api.example.com/mcp",
    headers={
        "Authorization": "Bearer your-token-here",
        "X-Custom-Header": "value"
    }
)
client = Client(transport)
```

### 3. SSE (Server-Sent Events)

**Status**: Deprecated - exists only for backward compatibility. Use HTTP transport for new projects.

**Configuration**:
```python
import uvicorn
from mcp.server.fastmcp import FastMCP

server = FastMCP("my-python-mcp")

if __name__ == "__main__":
    uvicorn.run(server.sse_app(), host="0.0.0.0", port=3000)
```

## Deployment Options

### Option 1: Local Development

**Fastest setup for testing and development**

```bash
# Run server directly
python server.py

# Or using FastMCP CLI
fastmcp run server.py
```

### Option 2: FastMCP Cloud (Managed Platform)

**Features**:
- One-click deployment from GitHub repository
- Automatic HTTPS endpoints
- Built-in authentication
- Zero configuration required
- Free tier available for personal servers

**Deployment Process**:
1. Visit [fastmcp.cloud](https://fastmcp.cloud/)
2. Sign in with your GitHub account
3. Create a project linked to your GitHub repository
4. Configure:
   - **Name**: Generates unique URL for your server
   - **Entrypoint**: Python file containing your FastMCP server (e.g., `echo.py`)
   - **Authentication**: Choose public access or restrict to organization members
5. Platform auto-detects dependencies from `requirements.txt` or `pyproject.toml`

**Authentication Control**:
- Disabled: Server is open to the public
- Enabled: Only organization members can connect

**Benefits**:
- Batteries-included deployment
- No YAML configuration needed
- Automatic dependency detection
- Built-in authentication system

### Option 3: Self-Hosted VPS Deployment

**Use Case**: Custom infrastructure, full control, private hosting

#### Basic VPS Setup

**Prerequisites**:
- VPS with Ubuntu/Debian (AWS, GCP, Azure, Hostinger, etc.)
- Python 3.8+ installed
- Root or sudo access

**Installation Steps**:
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Python and pip
sudo apt install python3 python3-pip -y

# Install FastMCP
pip3 install fastmcp

# Clone your repository
git clone https://github.com/your-repo/your-mcp-server.git
cd your-mcp-server

# Install dependencies
pip3 install -r requirements.txt

# Run server
python3 server.py
```

#### Production Setup with Nginx

**1. Install Nginx**:
```bash
sudo apt install nginx -y
```

**2. Configure Nginx Reverse Proxy** (`/etc/nginx/sites-available/mcp-server`):
```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**3. Enable Site**:
```bash
sudo ln -s /etc/nginx/sites-available/mcp-server /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

**4. Configure Firewall**:
```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

#### Running as a Service (systemd)

**Create service file** (`/etc/systemd/system/mcp-server.service`):
```ini
[Unit]
Description=FastMCP Server
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/your-mcp-server
ExecStart=/usr/bin/python3 server.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

**Enable and start service**:
```bash
sudo systemctl daemon-reload
sudo systemctl enable mcp-server
sudo systemctl start mcp-server
sudo systemctl status mcp-server
```

### Option 4: Docker Deployment

**Dockerfile Example**:
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "server.py"]
```

**Build and Run**:
```bash
# Build image
docker build -t my-mcp-server .

# Run container
docker run -d -p 8000:8000 --name mcp-server my-mcp-server

# View logs
docker logs -f mcp-server
```

**Docker Compose** (`docker-compose.yml`):
```yaml
version: '3.8'

services:
  mcp-server:
    build: .
    ports:
      - "8000:8000"
    restart: unless-stopped
    environment:
      - HOST=0.0.0.0
      - PORT=8000
```

**Run with Docker Compose**:
```bash
docker-compose up -d
```

### Option 5: Cloud Platform Deployments

#### Google Cloud Run

**Benefits**:
- Serverless, scales to zero
- Automatic HTTPS
- Pay per use

**Deployment**:
```bash
# Build and deploy
gcloud run deploy mcp-server \
  --source . \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

#### AWS/GCP/Azure VM

**Process**:
1. Provision a VM (t2.micro, e2-micro, B1s, etc.)
2. Install Python and dependencies
3. Deploy MCP server with HTTP transport
4. Configure security groups/firewall rules
5. Set up Nginx reverse proxy (optional)
6. Configure SSL with Let's Encrypt (recommended)

#### Kubernetes Deployment

**Deployment YAML**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mcp-server
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mcp-server
  template:
    metadata:
      labels:
        app: mcp-server
    spec:
      containers:
      - name: mcp-server
        image: your-registry/mcp-server:latest
        ports:
        - containerPort: 8000
---
apiVersion: v1
kind: Service
metadata:
  name: mcp-server
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8000
  selector:
    app: mcp-server
```

## Claude Desktop Configuration

Claude Desktop requires the `mcp-remote` proxy to connect to HTTP servers:

**Configuration** (`claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "my-http-server": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://127.0.0.1:8000/mcp/"],
      "env": {
        "MCP_TRANSPORT_STRATEGY": "http-only"
      }
    }
  }
}
```

## Security Best Practices

### 1. Authentication
- Use built-in authentication for FastMCP Cloud
- Implement token-based authentication for self-hosted deployments
- Add API keys or OAuth for production systems

### 2. HTTPS/SSL
```bash
# Install Certbot for Let's Encrypt
sudo apt install certbot python3-certbot-nginx -y

# Obtain SSL certificate
sudo certbot --nginx -d your-domain.com

# Auto-renewal
sudo certbot renew --dry-run
```

### 3. Environment Variables
```python
import os

API_KEY = os.getenv("API_KEY")
DATABASE_URL = os.getenv("DATABASE_URL")
```

### 4. Rate Limiting
Consider using Nginx rate limiting or application-level rate limiting:

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

location / {
    limit_req zone=api burst=20;
    proxy_pass http://localhost:8000;
}
```

## Monitoring and Logging

### Application Logging
```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('mcp_server.log'),
        logging.StreamHandler()
    ]
)
```

### System Monitoring
```bash
# View service logs
sudo journalctl -u mcp-server -f

# Docker logs
docker logs -f mcp-server

# Nginx access logs
sudo tail -f /var/log/nginx/access.log
```

## Deployment Decision Matrix

| Scenario | Recommended Option | Reason |
|----------|-------------------|--------|
| Quick prototype | Local STDIO | Fastest setup |
| Personal project | FastMCP Cloud | Free, zero config |
| Team project | FastMCP Cloud | Built-in auth, easy sharing |
| Enterprise | Self-hosted VPS/K8s | Full control, security compliance |
| High traffic | Kubernetes/Cloud Run | Auto-scaling, high availability |
| Cost-sensitive | Self-hosted VPS | One-time cost, full control |

## Common Issues and Solutions

### Issue 1: Port Already in Use
```bash
# Find process using port
sudo lsof -i :8000

# Kill process
sudo kill -9 <PID>
```

### Issue 2: Docker Container Can't Connect to Host
- Use `host.docker.internal` on Mac/Windows
- Use `--network host` on Linux

### Issue 3: Nginx 502 Bad Gateway
- Check if FastMCP server is running
- Verify proxy_pass URL is correct
- Check firewall rules

### Issue 4: SSL Certificate Issues
```bash
# Renew certificate
sudo certbot renew

# Check certificate status
sudo certbot certificates
```

## Resources

- Official Documentation: https://gofastmcp.com
- GitHub Repository: https://github.com/jlowin/fastmcp
- FastMCP Cloud: https://fastmcp.cloud
- PyPI Package: https://pypi.org/project/fastmcp/

## Conclusion

FastMCP provides flexible deployment options suitable for any scale:
- **Local STDIO** for quick testing
- **FastMCP Cloud** for hassle-free managed deployment
- **Self-hosted** for full control and customization
- **Container/K8s** for enterprise-grade scalability

Choose the deployment method that best fits your requirements for cost, control, and complexity.
