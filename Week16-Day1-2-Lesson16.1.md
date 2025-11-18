# TYDZIEŃ 16 - DZIEŃ 1-2: Docker Fundamentals & Containerization

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Rozumieć Docker fundamentals
- Tworzyć Dockerfile
- Budować Docker images
- Uruchamiać containers
- Mapować porty i volumes

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Docker Desktop zainstalowany ✅
- Node.js aplikacja ✅
- Terminal/CLI ✅
- Docker Hub account (opcjonalnie) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Co to Docker?

```
Docker = konteneryzacja aplikacji
- Image: blueprint (snapshot)
- Container: instancja image'u
- Dockerfile: instrukcje do budowy image'u
```

### 4.2 Dockerfile Instructions

```
FROM - base image
RUN - execute commands
COPY - copy files
WORKDIR - set working directory
EXPOSE - expose port
CMD - default command
```

### 4.3 Image vs Container

```
Image: niezmienialny plik
Container: uruchomiony process z image'u
```

## 5. KROK PO KROKU

### Krok 1: Instalacja Docker

**Windows/Mac:**
- Pobierz Docker Desktop
- Zainstaluj i uruchom

**Verify:**

```bash
docker --version
docker run hello-world
```

### Krok 2: Prosty Dockerfile

**Plik: `Dockerfile`**

```dockerfile
# ========================================
# BASE IMAGE
# ========================================
FROM node:18-alpine

# ========================================
# WORKING DIRECTORY
# ========================================
WORKDIR /app

# ========================================
# COPY DEPENDENCIES
# ========================================
COPY package*.json ./

# ========================================
# INSTALL DEPENDENCIES
# ========================================
RUN npm ci --only=production

# ========================================
# COPY APPLICATION
# ========================================
COPY . .

# ========================================
# EXPOSE PORT
# ========================================
EXPOSE 3000

# ========================================
# START APPLICATION
# ========================================
CMD ["node", "server.js"]
```

### Krok 3: .dockerignore

**Plik: `.dockerignore`**

```
node_modules
npm-debug.log
.env
.git
.gitignore
README.md
dist
build
.DS_Store
```

### Krok 4: Budowanie Image'u

```bash
# Build image
docker build -t my-app:1.0 .

# List images
docker images

# View image details
docker inspect my-app:1.0
```

### Krok 5: Uruchamianie Container'u

```bash
# ========================================
# BASIC RUN
# ========================================
docker run my-app:1.0

# ========================================
# RUN Z MAPOWANIEM PORTÓW
# ========================================
docker run -p 3000:3000 my-app:1.0

# ========================================
# RUN W TLE (detached)
# ========================================
docker run -d -p 3000:3000 --name my-container my-app:1.0

# ========================================
# RUN Z ENVIRONMENT VARIABLES
# ========================================
docker run -d -p 3000:3000 -e NODE_ENV=production my-app:1.0

# ========================================
# RUN Z VOLUME (mount directory)
# ========================================
docker run -d -p 3000:3000 -v $(pwd):/app my-app:1.0
```

### Krok 6: Zarządzanie Containers

```bash
# List running containers
docker ps

# List all containers
docker ps -a

# Stop container
docker stop container_id

# Start container
docker start container_id

# Remove container
docker rm container_id

# View logs
docker logs container_id

# View logs (follow)
docker logs -f container_id

# Execute command in container
docker exec -it container_id bash
```

### Krok 7: Multi-stage Build

**Plik: `Dockerfile` (optimized)**

```dockerfile
# ========================================
# BUILD STAGE
# ========================================
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# ========================================
# PRODUCTION STAGE
# ========================================
FROM node:18-alpine

WORKDIR /app

# Copy only production files
COPY package*.json ./

RUN npm ci --only=production

# Copy built files from builder
COPY --from=builder /app/dist ./dist

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

### Krok 8: Docker Networks

```bash
# Create network
docker network create my-network

# Run container on network
docker run -d --network my-network --name app my-app:1.0

# Run another container on same network
docker run -d --network my-network --name db mongo:latest

# Containers can communicate: app -> db:27017
```

### Krok 9: Volumes & Data Persistence

```bash
# Named volume
docker volume create my-data

# Run with named volume
docker run -d -v my-data:/app/data my-app:1.0

# Bind mount (host directory)
docker run -d -v /home/user/data:/app/data my-app:1.0

# View volumes
docker volume ls

# Inspect volume
docker volume inspect my-data
```

### Krok 10: Push do Registry

```bash
# Tag image
docker tag my-app:1.0 username/my-app:1.0

# Login to Docker Hub
docker login

# Push image
docker push username/my-app:1.0

# Pull image
docker pull username/my-app:1.0
```

## 6. KOD DO SKOPIOWANIA

### Production Dockerfile

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --only=production

COPY . .

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD node healthcheck.js

CMD ["node", "server.js"]
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Basic Image

1. Stwórz Dockerfile
2. Build image
3. Run container

### Ćwiczenie 2: Port Mapping

1. Map port 3000:3000
2. Access app in browser
3. Stop container

### Ćwiczenie 3: Volumes

1. Create named volume
2. Run with volume
3. Persist data

## 8. CZĘSTE BŁĘDY

### Błąd 1: Large image

```dockerfile
# ❌ BŁĄD
FROM node:18

# ✅ DOBRZE
FROM node:18-alpine  # ~150MB vs ~900MB
```

### Błąd 2: Cache busting

```dockerfile
# ❌ BŁĄD - cache miss każdego build'u
COPY . .
RUN npm ci

# ✅ DOBRZE - cache dependencies
COPY package*.json ./
RUN npm ci
COPY . .
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Docker basics  
✅ Dockerfile  
✅ Image building  
✅ Container management  
✅ Volumes & networks  

## 10. NASTĘPNA LEKCJA

**Lekcja 16.2: Docker Compose (Multi-container setup)**
- docker-compose.yml
- Services (app, db, redis)
- Networking & volumes

---

**Godzina**: 50 min  
**Typ**: Praktyczna