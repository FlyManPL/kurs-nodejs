# TYDZIEŃ 16 - DZIEŃ 5-6: Deployment Strategies & Production

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Deployować na VPS
- Konfigurować reverse proxy
- SSL/TLS certificates
- Monitoring i logs
- Auto-scaling

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. KONCEPCJE DO NAUKI

### 3.1 Deployment Flow

```
Development → docker-compose
Testing → docker-compose + tests
Production → Docker Swarm / Kubernetes
```

## 5. KROK PO KROKU

### Krok 1: Nginx Reverse Proxy

**docker-compose.yml:**

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: nginx-reverse-proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl
    networks:
      - app-network
    depends_on:
      - app
    restart: unless-stopped
```

**nginx.conf:**

```nginx
upstream app {
    server app:3000;
}

server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Krok 2: SSL/TLS with Let's Encrypt

```bash
# Install certbot
apt-get install certbot python3-certbot-nginx

# Get certificate
certbot certonly --standalone -d yourdomain.com

# Update nginx.conf with SSL
```

### Krok 3: Environment Setup

**production.env:**

```
NODE_ENV=production
PORT=3000
MONGODB_URI=mongodb://admin:password@mongo:27017/myapp
REDIS_HOST=redis
LOG_LEVEL=info
```

### Krok 4: Deployment Script

**deploy.sh:**

```bash
#!/bin/bash

# Stop current containers
docker-compose down

# Pull latest code
git pull origin main

# Build images
docker-compose build

# Start services
docker-compose -f docker-compose.yml up -d

# Run migrations
docker-compose exec app npm run migrate

# Check health
docker-compose ps
```

### Krok 5: Monitoring with Prometheus

```yaml
services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
```

### Krok 6: Logs Management

**Centralized logging:**

```yaml
services:
  app:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
        labels: "service=app"
```

### Krok 7: Backup Strategy

```bash
#!/bin/bash
# backup.sh

# Backup MongoDB
docker-compose exec mongo mongodump --out /backups/$(date +%Y%m%d)

# Backup files
tar -czf /backups/app-$(date +%Y%m%d).tar.gz ./app

# Upload to S3
aws s3 cp /backups s3://my-backups/ --recursive
```

### Krok 8: Blue-Green Deployment

```yaml
version: '3.9'

services:
  app-blue:
    build: .
    ports:
      - "3001:3000"
    environment:
      - VERSION=blue

  app-green:
    build: .
    ports:
      - "3002:3000"
    environment:
      - VERSION=green

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
```

### Krok 9: Graceful Shutdown

```javascript
// server.js
const gracefulShutdown = () => {
  console.log('Shutting down gracefully...');
  
  server.close(async () => {
    await mongoose.connection.close();
    process.exit(0);
  });
  
  // Force shutdown after 30 seconds
  setTimeout(() => {
    process.exit(1);
  }, 30000);
};

process.on('SIGTERM', gracefulShutdown);
process.on('SIGINT', gracefulShutdown);
```

### Krok 10: Health Checks

```javascript
// routes/health.js
app.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    uptime: process.uptime(),
    timestamp: new Date()
  });
});
```

## 6. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Reverse proxy  
✅ SSL/TLS  
✅ Deployment strategy  
✅ Monitoring  
✅ Backup strategy  

---

**Godzina**: 50 min  
**Typ**: Praktyczna