# TYDZIEŃ 18 - DZIEŃ 1-2: Architektura SaaS & Setup Projektu

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Zaprojektować architekturę kompletnego systemu SaaS
- Utworzyć monorepo z strukturą backendową i frontendową
- Zaplanować backlog funkcjonalny i techniczny
- Ustawić repozytorium GitHub z CI/CD placeholder
- Przygotować środowisko do developmentu

## 2. CZAS POTRZEBNY

**120 minut** (30 min planowanie, 40 min setup, 50 min inicjalizacja kodu)

## 3. WYMAGANE NARZĘDZIA

- Edytor kodu (VS Code) ✅
- Git zainstalowany ✅
- Node.js 18+ ✅
- Narzędzie do rysowania (Miro, draw.io, lub papier) ✅
- Konto GitHub ✅
- Terminal/PowerShell ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Architektura SaaS

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND (React)                        │
│              Dashboard | Settings | Reports | Auth              │
└─────────────────────────┬─────────────────────────────────────────┘
                          │ REST API + WebSocket
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BACKEND (Express.js)                         │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ API Layer: /api/auth /api/teams /api/analytics /api/...   │  │
│  │ Business Logic: Services, Controllers                    │  │
│  │ Database: MongoDB (Users, Teams, Events, Reports)        │  │
│  │ Cache: Redis (Sessions, Metrics)                         │  │
│  │ Real-time: Socket.IO (Notifications, Live Updates)       │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                          │
     ┌────────────────────┼────────────────────┐
     ▼                    ▼                    ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│   MongoDB    │   │    Redis     │   │  Stripe API  │
│   Database   │   │   Caching    │   │   Payments   │
└──────────────┘   └──────────────┘   └──────────────┘
```

### 4.2 Multi-Tenant Architecture

```
Request from User A (Team 1)
  ↓
Middleware: Extract teamId from JWT
  ↓
Query: db.find({ teamId: 'team1_id' })
  ↓
Return only Team 1 data
  ↓
Response to User A

Key: Every query filtered by teamId
```

### 4.3 Project Structure

```
saas-analytics/
├── .github/
│   └── workflows/
│       ├── backend-ci.yml
│       ├── frontend-ci.yml
│       └── deploy.yml
├── backend/
│   ├── src/
│   │   ├── api/
│   │   │   ├── auth/
│   │   │   │   ├── auth.controller.ts
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── auth.routes.ts
│   │   │   │   └── auth.test.ts
│   │   │   ├── teams/
│   │   │   ├── analytics/
│   │   │   ├── billing/
│   │   │   └── reports/
│   │   ├── models/
│   │   │   ├── User.ts
│   │   │   ├── Team.ts
│   │   │   ├── Event.ts
│   │   │   └── Report.ts
│   │   ├── middleware/
│   │   │   ├── auth.ts
│   │   │   ├── errorHandler.ts
│   │   │   ├── validation.ts
│   │   │   └── tenant.ts
│   │   ├── services/
│   │   │   ├── auth.service.ts
│   │   │   ├── analytics.service.ts
│   │   │   └── billing.service.ts
│   │   ├── utils/
│   │   │   ├── logger.ts
│   │   │   ├── errors.ts
│   │   │   └── validators.ts
│   │   ├── app.ts
│   │   ├── server.ts
│   │   └── config.ts
│   ├── tests/
│   │   ├── unit/
│   │   └── integration/
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Auth/
│   │   │   ├── Dashboard/
│   │   │   ├── Teams/
│   │   │   ├── Analytics/
│   │   │   └── Billing/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── hooks/
│   │   ├── utils/
│   │   ├── App.tsx
│   │   └── index.tsx
│   ├── public/
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
├── .gitignore
├── README.md
└── BACKLOG.md
```

## 5. KROK PO KROKU

### Krok 1: Wizualizacja systemu

Narysuj diagram pokazujący:
- Frontend (React)
- Backend (Express)
- Bazy danych (MongoDB, Redis)
- External APIs (Stripe)
- Connections między nimi

### Krok 2: Tworzenie backlogu

**Epics (główne cechy):**

```markdown
# BACKLOG

## Epic 1: Authentication & Authorization
- [ ] User registration
- [ ] User login
- [ ] JWT tokens
- [ ] Password hashing
- [ ] Refresh tokens
- [ ] Logout

## Epic 2: Team Management
- [ ] Create team
- [ ] Invite members
- [ ] Manage roles
- [ ] Delete team
- [ ] Team settings

## Epic 3: Analytics Tracking
- [ ] Track events
- [ ] Store events
- [ ] Query events
- [ ] Real-time updates

## Epic 4: Dashboard & Reports
- [ ] Dashboard view
- [ ] Charts (daily, weekly, monthly)
- [ ] Generate PDF reports
- [ ] Export CSV
- [ ] Share reports

## Epic 5: Billing & Subscriptions
- [ ] Pricing plans
- [ ] Stripe integration
- [ ] Payment handling
- [ ] Invoice generation
- [ ] Subscription management

## Epic 6: Real-time Features
- [ ] Live notifications
- [ ] User presence
- [ ] Real-time metrics
- [ ] Typing indicators

## Epic 7: DevOps & Infrastructure
- [ ] Docker setup
- [ ] Kubernetes manifests
- [ ] CI/CD pipeline
- [ ] Monitoring
- [ ] Logging
```

### Krok 3: Inicjalizacja repozytorium

```bash
# Utwórz katalog
mkdir saas-analytics
cd saas-analytics

# Inicjalizuj git
git init

# Utwórz strukturę folderów
mkdir -p backend frontend .github/workflows

# Utwórz README
echo "# SaaS Analytics Platform" > README.md
echo "Full-stack SaaS application for real-time event analytics" >> README.md

# Initial commit
git add .
git commit -m "feat: initial project structure"
```

### Krok 4: Backend setup

```bash
cd backend

# Inicjalizuj Node project
npm init -y

# Zainstaluj zależności
npm install express typescript ts-node @types/express
npm install mongoose jsonwebtoken bcrypt
npm install socket.io redis
npm install dotenv axios stripe

# Dev dependencies
npm install --save-dev @types/node @types/mongoose @types/jsonwebtoken
npm install --save-dev prettier eslint jest @types/jest
npm install --save-dev nodemon

# Utwórz tsconfig.json
npx tsc --init

# Utwórz src folder
mkdir src

# Utwórz .env.example
cat > .env.example << 'EOF'
NODE_ENV=development
PORT=3000
MONGODB_URI=mongodb://localhost:27017/saas-analytics
JWT_SECRET=your_jwt_secret_key
JWT_REFRESH_SECRET=your_refresh_secret
REDIS_URL=redis://localhost:6379
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
EOF
```

### Krok 5: Frontend setup

```bash
cd ../frontend

# Utwórz React app z Vite
npm create vite@latest . -- --template react-ts

# Zainstaluj zależności
npm install
npm install axios socket.io-client
npm install @tanstack/react-query zustand
npm install recharts tailwindcss

# Install Tailwind
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### Krok 6: Docker setup

**Plik: `docker-compose.yml`**

```yaml
version: '3.9'

services:
  mongodb:
    image: mongo:7
    container_name: saas-mongodb
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password

  redis:
    image: redis:7-alpine
    container_name: saas-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: saas-backend
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
      MONGODB_URI: mongodb://admin:password@mongodb:27017/saas-analytics
      REDIS_URL: redis://redis:6379
    depends_on:
      - mongodb
      - redis
    volumes:
      - ./backend/src:/app/src
    command: npm run dev

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: saas-frontend
    ports:
      - "5173:5173"
    volumes:
      - ./frontend/src:/app/src
    command: npm run dev

volumes:
  mongodb_data:
  redis_data:
```

### Krok 7: GitHub Actions workflow

**Plik: `.github/workflows/backend-ci.yml`**

```yaml
name: Backend CI

on:
  push:
    branches: [main, develop]
    paths:
      - 'backend/**'
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: cd backend && npm ci
      
      - name: Run tests
        run: cd backend && npm test
      
      - name: Run linter
        run: cd backend && npm run lint
```

### Krok 8: Development scripts

**Plik: `backend/package.json`**

```json
{
  "scripts": {
    "dev": "ts-node-dev --respawn src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "test": "jest",
    "test:watch": "jest --watch",
    "lint": "eslint src/**/*.ts",
    "format": "prettier --write src/**/*.ts"
  }
}
```

## 6. KOD DO SKOPIOWANIA

### Skeleton backendowy

```typescript
// src/server.ts
import express from 'express';
import mongoose from 'mongoose';
import dotenv from 'dotenv';

dotenv.config();

const app = express();
const PORT = process.env.PORT || 3000;

app.use(express.json());

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date() });
});

// MongoDB connection
mongoose.connect(process.env.MONGODB_URI!)
  .then(() => console.log('Connected to MongoDB'))
  .catch(err => console.error('MongoDB error:', err));

app.listen(PORT, () => {
  console.log(`🚀 Server running on port ${PORT}`);
});

export default app;
```

## 7. ĆWICZENIA PRAKTYCZNE

1. **Narysuj diagram systemu** - wszystkie komponenty i zależności
2. **Stwórz backlog** w formacie Markdown z min. 30 stories
3. **Zainicjalizuj repozytoria** (backend + frontend)
4. **Utwórz docker-compose.yml** i uruchom `docker-compose up`
5. **Zrób pierwszy commit** z komunikatem "feat: project setup"

## 8. CZĘSTE BŁĘDY

- ❌ Zbyt skomplikowana architektura na start
- ❌ Brak planu - zaraz zaczyna się coding chaos
- ❌ Ignorowanie struktury folderów
- ❌ Brak .env.example (problemy w zespole)
- ❌ Zapomniane Docker setup od początku

✅ Rozwiązanie: Zaplanuj metodycznie, dokumentuj każdy krok

## 9. PODSUMOWANIE

Po dzisiaj umiesz:
✅ Zaprojektować architekturę SaaS
✅ Stworzyć backlog funkcjonalny
✅ Zainicjalizować monorepo
✅ Ustawić Docker development environment
✅ Przygotować GitHub workflows

## 10. NASTĘPNA LEKCJA

**Dzień 3-4: Modele danych & Backend API**
- Mongoose schematy
- Authentication endpoints
- Team management API
- Error handling

---

**Godzina**: 120 minut  
**Typ**: Setup & Planning  
**Następna**: Backend API fundamentals