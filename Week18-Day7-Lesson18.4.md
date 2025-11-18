# TYDZIEŃ 18 - DZIEŃ 7: Testing & Deployment

## 1. CEL LEKCJI

Po ukończeniu będziesz umieć:
- Pisać unit testy (Jest)
- Pisać E2E testy (Cypress)
- Budować Docker images
- Deployować na localhost z docker-compose
- Setupować GitHub Actions

## 2. CZAS POTRZEBNY

**150 minut** (30 min unit testy, 40 min E2E, 40 min Docker, 40 min deployment)

## 3. WYMAGANE NARZĘDZIA

- Jest ✅
- Cypress ✅
- Docker ✅
- GitHub Actions ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Testing Pyramid

```
         /\
        /  \
       / E2E \        Few, end-to-end
      /______\
      /      \
     / Integ. \      Some, integration
    /________\
    /          \
   / Unit Tests \   Many, fast
  /__________\
```

### 4.2 Test Structure

```
describe('AuthService', () => {
  describe('register', () => {
    it('should create new user', async () => {
      // Arrange
      // Act
      // Assert
    });
    
    it('should reject duplicate email', async () => {
      // Should throw error
    });
  });
});
```

## 5. KROK PO KROKU

### Krok 1: Unit Tests

**Plik: `backend/src/__tests__/auth.service.test.ts`**

```typescript
import authService from '../services/auth.service';
import User from '../models/User';

jest.mock('../models/User');

describe('AuthService', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });
  
  describe('register', () => {
    it('should create new user', async () => {
      const mockUser = {
        _id: '123',
        email: 'test@example.com',
        name: 'Test User',
        toObject: () => ({ email: 'test@example.com', name: 'Test User' })
      };
      
      (User.findOne as jest.Mock).mockResolvedValue(null);
      (User.create as jest.Mock).mockResolvedValue(mockUser);
      
      const result = await authService.register(
        'test@example.com',
        'password123',
        'Test User'
      );
      
      expect(result.accessToken).toBeDefined();
      expect(result.user).toBeDefined();
    });
    
    it('should reject duplicate email', async () => {
      (User.findOne as jest.Mock).mockResolvedValue({ email: 'test@example.com' });
      
      await expect(
        authService.register('test@example.com', 'password123', 'Test')
      ).rejects.toThrow('Email exists');
    });
  });
});
```

### Krok 2: Integration Tests

**Plik: `backend/src/__tests__/auth.routes.test.ts`**

```typescript
import request from 'supertest';
import app from '../app';
import User from '../models/User';
import mongoose from 'mongoose';

describe('Auth Routes', () => {
  beforeAll(async () => {
    await mongoose.connect(process.env.MONGODB_TEST_URI!);
  });
  
  afterAll(async () => {
    await mongoose.disconnect();
  });
  
  afterEach(async () => {
    await User.deleteMany({});
  });
  
  describe('POST /api/auth/register', () => {
    it('should register new user', async () => {
      const res = await request(app)
        .post('/api/auth/register')
        .send({
          email: 'test@example.com',
          password: 'Password123!',
          name: 'Test User'
        });
      
      expect(res.status).toBe(201);
      expect(res.body.accessToken).toBeDefined();
      expect(res.body.user.email).toBe('test@example.com');
    });
    
    it('should return 400 on missing fields', async () => {
      const res = await request(app)
        .post('/api/auth/register')
        .send({ email: 'test@example.com' });
      
      expect(res.status).toBe(400);
    });
  });
  
  describe('POST /api/auth/login', () => {
    beforeEach(async () => {
      await User.create({
        email: 'test@example.com',
        password: 'Password123!',
        name: 'Test User'
      });
    });
    
    it('should login user', async () => {
      const res = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'test@example.com',
          password: 'Password123!'
        });
      
      expect(res.status).toBe(200);
      expect(res.body.accessToken).toBeDefined();
    });
    
    it('should reject invalid password', async () => {
      const res = await request(app)
        .post('/api/auth/login')
        .send({
          email: 'test@example.com',
          password: 'wrong'
        });
      
      expect(res.status).toBe(401);
    });
  });
});
```

### Krok 3: E2E Tests

**Plik: `frontend/cypress/e2e/auth.cy.ts`**

```typescript
describe('Authentication Flow', () => {
  beforeEach(() => {
    cy.visit('http://localhost:5173/login');
  });
  
  it('should register new user', () => {
    cy.visit('http://localhost:5173/register');
    
    cy.get('input[type="email"]').type('newuser@example.com');
    cy.get('input[type="password"]').first().type('Password123!');
    cy.get('input[type="text"]').type('New User');
    cy.get('button[type="submit"]').click();
    
    cy.url().should('include', '/dashboard');
    cy.contains('Welcome, New User').should('be.visible');
  });
  
  it('should login user', () => {
    cy.get('input[type="email"]').type('test@example.com');
    cy.get('input[type="password"]').type('Password123!');
    cy.get('button[type="submit"]').click();
    
    cy.url().should('include', '/dashboard');
  });
  
  it('should show error on invalid credentials', () => {
    cy.get('input[type="email"]').type('test@example.com');
    cy.get('input[type="password"]').type('wrongpassword');
    cy.get('button[type="submit"]').click();
    
    cy.contains('Login failed').should('be.visible');
  });
});
```

### Krok 4: Backend Dockerfile

**Plik: `backend/Dockerfile`**

```dockerfile
# Build stage
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY --from=builder /app/dist ./dist

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

### Krok 5: Frontend Dockerfile

**Plik: `frontend/Dockerfile`**

```dockerfile
# Build stage
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Krok 6: Docker Compose Update

**Plik: `docker-compose.yml` (update)**

```yaml
version: '3.9'

services:
  mongodb:
    image: mongo:7
    container_name: saas-mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    volumes:
      - mongodb_data:/data/db
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017

  redis:
    image: redis:7-alpine
    container_name: saas-redis
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]

  backend:
    build: ./backend
    container_name: saas-backend
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      MONGODB_URI: mongodb://admin:password@mongodb:27017/saas-analytics
      REDIS_URL: redis://redis:6379
    depends_on:
      mongodb:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  frontend:
    build: ./frontend
    container_name: saas-frontend
    ports:
      - "80:80"
    depends_on:
      - backend
    restart: unless-stopped

volumes:
  mongodb_data:
  redis_data:
```

### Krok 7: GitHub Actions

**Plik: `.github/workflows/ci.yml`**

```yaml
name: CI

on: [push, pull_request]

jobs:
  backend-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: cd backend && npm ci
      - run: cd backend && npm test
      - run: cd backend && npm run build

  frontend-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: cd frontend && npm ci
      - run: cd frontend && npm run build

  docker-build:
    needs: [backend-test, frontend-test]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: docker/build-push-action@v4
        with:
          context: ./backend
          push: false
      - uses: docker/build-push-action@v4
        with:
          context: ./frontend
          push: false
```

## 6. KOD DO SKOPIOWANIA

- Wszystko z kroków 1-7 powyżej

## 7. ĆWICZENIA PRAKTYCZNE

1. Uruchom `npm test` w backend
2. Uruchom `npm run cypress` w frontend
3. Build Docker images: `docker build -t saas-backend:1.0 ./backend`
4. Uruchom `docker-compose up`
5. Test całego stacku na localhost

## 8. CZĘSTE BŁĘDY

- ❌ Brak mocking w testach
- ❌ E2E bez waits (race conditions)
- ❌ Docker bez healthchecks
- ❌ Brak GitHub Actions cache
- ❌ Production images zbyt duże

## 9. PODSUMOWANIE

✅ Unit & integration testing  
✅ E2E testing z Cypress  
✅ Docker containerization  
✅ docker-compose orchestration  
✅ CI/CD pipeline setup  
✅ Gotowy do deployment!  

## 10. NASTĘPNA LEKCJA

**Tydzień 19: Production Kubernetes Deployment**
- K8s manifests
- Helm charts
- Production monitoring

---

**Godzina**: 150 minut  
**Typ**: Testing & Deployment  
**Status**: 🎉 TYDZIEŃ 18 COMPLETE!