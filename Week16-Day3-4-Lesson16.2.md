# TYDZIEŃ 16 - DZIEŃ 3-4: Docker Compose & Multi-container Setup

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć docker-compose.yml
- Uruchamiać multi-container setup
- Konfigurować services
- Zarządzać networking i volumes

## 2. CZAS POTRZEBNY

**55 minut** (10 min teoria + 45 min praktyka)

## 3. KONCEPCJE DO NAUKI

### 3.1 Docker Compose

```
docker-compose.yml = config dla multi-container
Services: app, database, cache
Networking: automatic
Volumes: persistent storage
```

## 5. KROK PO KROKU

### Krok 1: docker-compose.yml Setup

**Plik: `docker-compose.yml`**

```yaml
version: '3.9'

services:
  # ========================================
  # NODE.JS APPLICATION
  # ========================================
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: app-container
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - MONGODB_URI=mongodb://mongo:27017/myapp
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - mongo
      - redis
    networks:
      - app-network
    restart: unless-stopped
    volumes:
      - ./logs:/app/logs

  # ========================================
  # MONGODB
  # ========================================
  mongo:
    image: mongo:latest
    container_name: mongo-container
    environment:
      - MONGO_INITDB_ROOT_USERNAME=admin
      - MONGO_INITDB_ROOT_PASSWORD=password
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
    image: redis:latest
    container_name: redis-container
    ports:
      - "6379:6379"
    networks:
      - app-network
    volumes:
      - redis-data:/data
    restart: unless-stopped

# ========================================
# NETWORKS
# ========================================
networks:
  app-network:
    driver: bridge

# ========================================
# VOLUMES
# ========================================
volumes:
  mongo-data:
  redis-data:
```

### Krok 2: Basic Commands

```bash
# Start all services
docker-compose up

# Start in background
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs -f

# View logs specific service
docker-compose logs -f app

# List services
docker-compose ps

# Execute command in service
docker-compose exec app bash
```

### Krok 3: Environment Variables

**Plik: `.env`**

```
NODE_ENV=production
PORT=3000
MONGODB_URI=mongodb://mongo:27017/myapp
REDIS_HOST=redis
REDIS_PORT=6379
```

**docker-compose.yml:**

```yaml
services:
  app:
    environment:
      - NODE_ENV=${NODE_ENV}
      - MONGODB_URI=${MONGODB_URI}
```

### Krok 4: Health Checks

```yaml
services:
  app:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  mongo:
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017
      interval: 10s
      timeout: 5s
      retries: 5
```

### Krok 5: Logging

```yaml
services:
  app:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### Krok 6: Resource Limits

```yaml
services:
  app:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
```

### Krok 7: Development vs Production

**docker-compose.dev.yml:**

```yaml
version: '3.9'

services:
  app:
    build:
      context: .
    volumes:
      - .:/app  # Hot reload
    environment:
      - NODE_ENV=development
    command: npm run dev

  mongo:
    image: mongo:latest
```

**Commands:**

```bash
# Development
docker-compose -f docker-compose.dev.yml up

# Production
docker-compose -f docker-compose.yml up -d
```

### Krok 8: Networking Between Services

```javascript
// Node.js app can access MongoDB at:
// mongodb://mongo:27017
// NOT localhost!

const mongoUri = process.env.MONGODB_URI || 'mongodb://mongo:27017/myapp';

mongoose.connect(mongoUri);
```

### Krok 9: Backup & Restore MongoDB

```bash
# Backup
docker-compose exec mongo mongodump --out /backup

# Restore
docker-compose exec mongo mongorestore /backup
```

### Krok 10: Scaling Services

```yaml
services:
  app:
    deploy:
      replicas: 3  # Run 3 instances
```

## 6. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ docker-compose.yml  
✅ Multi-container setup  
✅ Networking  
✅ Volumes  
✅ Environment config  

---

**Godzina**: 55 min  
**Typ**: Praktyczna