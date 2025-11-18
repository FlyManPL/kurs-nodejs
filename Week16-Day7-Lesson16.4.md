# TYDZIEŃ 16 - DZIEŃ 7: Sesja praktyczna - Full Stack Deployment

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Deployować complete stack
- Testować deployment
- Rollback if needed
- Monitor production

## 2. CZAS POTRZEBNY

**90 minut** (70 min kodowanie + 20 min testing)

## 3. PROJEKT: Complete Stack Deployment

**Stack:**
- Express.js API
- MongoDB database
- Redis cache
- Nginx reverse proxy
- SSL/TLS

## 4. STRUKTURA

```
deployment/
├── app/
├── docker-compose.yml
├── nginx.conf
├── .env.production
├── deploy.sh
└── backup.sh
```

## 5. KOMPLETNY docker-compose.yml

```yaml
version: '3.9'

services:
  # ========================================
  # NGINX REVERSE PROXY
  # ========================================
  nginx:
    image: nginx:alpine
    container_name: nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    networks:
      - app-network
    depends_on:
      - app
    restart: unless-stopped

  # ========================================
  # NODE.JS APP
  # ========================================
  app:
    build:
      context: ./app
      dockerfile: Dockerfile
    container_name: app
    environment:
      - NODE_ENV=production
      - PORT=3000
      - MONGODB_URI=mongodb://mongo:27017/myapp
      - REDIS_HOST=redis
    depends_on:
      - mongo
      - redis
    networks:
      - app-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # ========================================
  # MONGODB
  # ========================================
  mongo:
    image: mongo:latest
    container_name: mongo
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=secure_password
    ports:
      - "27017:27017"
    networks:
      - app-network
    volumes:
      - mongo-data:/data/db
    restart: unless-stopped

  # ========================================
  # REDIS
  # ========================================
  redis:
    image: redis:alpine
    container_name: redis
    ports:
      - "6379:6379"
    networks:
      - app-network
    volumes:
      - redis-data:/data
    restart: unless-stopped

networks:
  app-network:
    driver: bridge

volumes:
  mongo-data:
  redis-data:
```

## 6. DEPLOYMENT CHECKLIST

```
✅ Docker installed
✅ docker-compose.yml configured
✅ .env.production set
✅ Dockerfile optimized
✅ nginx.conf configured
✅ SSL certificates ready
✅ Health checks defined
✅ Monitoring setup
✅ Backup scripts ready
✅ Deploy script ready
```

## 7. DEPLOYMENT PROCESS

```bash
# 1. SSH to server
ssh root@your-server.com

# 2. Clone repo
git clone https://github.com/user/repo.git
cd repo

# 3. Create .env
cp .env.example .env.production
# Edit .env.production with production values

# 4. Build and start
docker-compose -f docker-compose.yml up -d

# 5. Verify
docker-compose ps
curl http://localhost/health

# 6. Setup SSL
certbot certonly --standalone -d yourdomain.com

# 7. Update nginx with SSL
# Edit nginx.conf with certificates

# 8. Reload nginx
docker-compose exec nginx nginx -s reload

# 9. Check logs
docker-compose logs -f app
```

## 8. MONITORING

```bash
# View all logs
docker-compose logs

# Specific service
docker-compose logs app

# Real-time
docker-compose logs -f app

# View resource usage
docker stats
```

## 9. ROLLBACK STRATEGY

```bash
# Tag images by version
docker tag app:latest app:v1.0

# Keep previous version
docker-compose down
git checkout previous-commit
docker-compose up -d
```

## 10. PRODUCTION READINESS

**Security:**
- ✅ SSL/TLS
- ✅ Environment variables (no secrets in code)
- ✅ Rate limiting
- ✅ Input validation
- ✅ SQL injection protection (Mongoose)

**Performance:**
- ✅ Caching (Redis)
- ✅ Database indexing
- ✅ Compression (gzip)
- ✅ Connection pooling

**Reliability:**
- ✅ Health checks
- ✅ Restart policies
- ✅ Graceful shutdown
- ✅ Backup strategy

---

**Status**: 🎉 TYDZIEŃ 16 - DOCKER & DEPLOYMENT OPANOWANY!