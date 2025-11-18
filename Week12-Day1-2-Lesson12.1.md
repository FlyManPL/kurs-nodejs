# TYDZIEŃ 12 - DZIEŃ 1-2: Environment Variables i Konfiguracja (.env)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć i zarządzać plikami `.env`
- Ładować zmienne środowiskowe
- Konfigurować różne środowiska (dev, test, prod)
- Chrzcić sensitive data
- Implementować konfigurację aplikacji

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode ✅
- dotenv package (npm install dotenv) ✅
- Git (dla .gitignore) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Co to są Environment Variables?

```javascript
// NIGDY nie rób tego!
const dbPassword = 'mySecretPassword123';
const apiKey = 'sk_live_1234567890';

// ZAWSZE używaj zmiennych środowiskowych
const dbPassword = process.env.DB_PASSWORD;
const apiKey = process.env.API_KEY;
```

### 4.2 Gdzie są przechowywane?

```
DEVELOPMENT:   .env file (lokalny, git ignored)
PRODUCTION:    Environment variables (server config)
CI/CD:         Secrets management (GitHub Actions, etc.)
TESTING:       .env.test file
```

### 4.3 Best Practices

```javascript
// Struktura:
// .env              ← Dev variables (git ignored)
// .env.example      ← Template (w git!)
// .env.test         ← Test variables
// .env.production   ← Production (na serwerze, NIE w git!)
```

## 5. KROK PO KROKU

### Krok 1: Instalacja dotenv

```bash
npm install dotenv
```

### Krok 2: Plik .env

**Plik: `.env`**

```env
# ========================================
# DATABASE
# ========================================
MONGODB_URI=mongodb+srv://admin:password@cluster.mongodb.net/myapp?retryWrites=true&w=majority
DB_NAME=myapp

# ========================================
# SERVER
# ========================================
PORT=3000
NODE_ENV=development
HOST=localhost

# ========================================
# JWT
# ========================================
JWT_SECRET=super_secret_key_min_32_characters_long_1234567890
JWT_REFRESH_SECRET=refresh_secret_min_32_characters_long_1234567890
JWT_EXPIRE=15m
JWT_REFRESH_EXPIRE=7d

# ========================================
# THIRD PARTY SERVICES
# ========================================
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password

# ========================================
# EXTERNAL APIS
# ========================================
STRIPE_API_KEY=sk_test_xxxxx
STRIPE_SECRET=sk_secret_xxxxx
GOOGLE_MAPS_API_KEY=xxx

# ========================================
# LOGGING
# ========================================
LOG_LEVEL=debug
LOG_FILE=./logs/app.log

# ========================================
# REDIS
# ========================================
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=

# ========================================
# CORS
# ========================================
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
```

### Krok 3: Load Environment Variables

**Plik: `config/env.js`** (na początku aplikacji)

```javascript
// ========================================
// ŁADOWANIE ZMIENNYCH ŚRODOWISKOWYCH
// ========================================

require('dotenv').config();

// Weryfikuj wymagane zmienne
const requiredEnvVars = [
  'PORT',
  'NODE_ENV',
  'MONGODB_URI',
  'JWT_SECRET'
];

requiredEnvVars.forEach(envVar => {
  if (!process.env[envVar]) {
    throw new Error(`Missing required environment variable: ${envVar}`);
  }
});

// Export konfiguracja
module.exports = {
  // Server
  port: process.env.PORT || 3000,
  nodeEnv: process.env.NODE_ENV || 'development',
  host: process.env.HOST || 'localhost',
  
  // Database
  mongodbUri: process.env.MONGODB_URI,
  dbName: process.env.DB_NAME || 'myapp',
  
  // JWT
  jwt: {
    secret: process.env.JWT_SECRET,
    refreshSecret: process.env.JWT_REFRESH_SECRET,
    expiresIn: process.env.JWT_EXPIRE || '15m',
    refreshExpiresIn: process.env.JWT_REFRESH_EXPIRE || '7d'
  },
  
  // Email
  smtp: {
    host: process.env.SMTP_HOST,
    port: process.env.SMTP_PORT,
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS
  },
  
  // APIs
  stripe: {
    apiKey: process.env.STRIPE_API_KEY,
    secret: process.env.STRIPE_SECRET
  },
  
  // Logging
  logging: {
    level: process.env.LOG_LEVEL || 'info',
    file: process.env.LOG_FILE || './logs/app.log'
  },
  
  // Redis
  redis: {
    url: process.env.REDIS_URL || 'redis://localhost:6379',
    password: process.env.REDIS_PASSWORD
  },
  
  // CORS
  cors: {
    origins: (process.env.ALLOWED_ORIGINS || 'localhost:3000').split(',')
  }
};
```

### Krok 4: Użycie w aplikacji

**Plik: `app.js`**

```javascript
const express = require('express');
const mongoose = require('mongoose');
const config = require('./config/env');

const app = express();

// ========================================
// MIDDLEWARE
// ========================================
app.use(express.json());

// ========================================
// DATABASE
// ========================================
mongoose.connect(config.mongodbUri, {
  dbName: config.dbName
})
  .then(() => console.log('✅ MongoDB connected'))
  .catch(err => console.error('❌ DB error:', err));

// ========================================
// ROUTES
// ========================================
app.get('/', (req, res) => {
  res.json({
    message: 'Welcome',
    environment: config.nodeEnv,
    port: config.port
  });
});

// ========================================
// START SERVER
// ========================================
const PORT = config.port;
app.listen(PORT, config.host, () => {
  console.log(`
╔════════════════════════════════╗
║  🚀 Server Started             ║
╠════════════════════════════════╣
║  📍 ${config.host}:${PORT}
║  🌍 Environment: ${config.nodeEnv}
║  🗄️  Database: ${config.dbName}
╚════════════════════════════════╝
  `);
});

module.exports = app;
```

### Krok 5: JWT Config Example

**Plik: `utils/jwt.js`**

```javascript
const jwt = require('jsonwebtoken');
const config = require('../config/env');

const generateAccessToken = (userId) => {
  return jwt.sign(
    { userId },
    config.jwt.secret,  // ← Z config!
    { expiresIn: config.jwt.expiresIn }
  );
};

const generateRefreshToken = (userId) => {
  return jwt.sign(
    { userId },
    config.jwt.refreshSecret,
    { expiresIn: config.jwt.refreshExpiresIn }
  );
};

const verifyAccessToken = (token) => {
  return jwt.verify(token, config.jwt.secret);
};

module.exports = {
  generateAccessToken,
  generateRefreshToken,
  verifyAccessToken
};
```

### Krok 6: .env.example (Template)

**Plik: `.env.example`** (dla developerów)

```env
# Skopiuj do .env i wypełnij wartościami
# cp .env.example .env

PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/dbname
JWT_SECRET=your-secret-key-here-min-32-chars
REDIS_URL=redis://localhost:6379
LOG_LEVEL=debug
```

### Krok 7: .gitignore

**Plik: `.gitignore`**

```
# ========================================
# Environment variables - NIGDY nie commituj!
# ========================================
.env
.env.local
.env.*.local

# ========================================
# Sensitive data
# ========================================
*.key
*.pem
secret.json

# ========================================
# Node
# ========================================
node_modules/
npm-debug.log
package-lock.json

# ========================================
# Logs
# ========================================
logs/
*.log

# ========================================
# Build
# ========================================
dist/
build/
```

### Krok 8: Różne środowiska

**Plik: `.env.development`**

```env
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/myapp_dev
JWT_SECRET=dev-secret-key-123456789012345678
LOG_LEVEL=debug
DEBUG=*
```

**Plik: `.env.test`**

```env
NODE_ENV=test
MONGODB_URI=mongodb://localhost:27017/myapp_test
JWT_SECRET=test-secret-key-123456789012345678
LOG_LEVEL=error
```

**Plik: `.env.production`** (NIE w git!)

```env
NODE_ENV=production
MONGODB_URI=mongodb+srv://user:pass@prod-cluster.mongodb.net/myapp
JWT_SECRET=SUPER_SECRET_PRODUCTION_KEY_MIN_32_CHARS_1234567890
LOG_LEVEL=warn
ALLOWED_ORIGINS=https://myapp.com
```

### Krok 9: Loading na podstawie NODE_ENV

**Plik: `config/env.js`** - Update:

```javascript
const path = require('path');

// Załaduj .env.<NODE_ENV>
const envFile = process.env.NODE_ENV 
  ? `.env.${process.env.NODE_ENV}`
  : '.env';

require('dotenv').config({ 
  path: path.resolve(__dirname, `../${envFile}`) 
});

// Weryfikuj
// ...
```

**Uruchamianie:**

```bash
# Development (domyślnie .env)
npm start

# Test environment
NODE_ENV=test npm test

# Production
NODE_ENV=production npm start
```

### Krok 10: Runtime Configuration

```javascript
// Access w dowolnym miejscu
const config = require('./config/env');

// Używaj zamiast hard-codowanych wartości
const stripe = require('stripe')(config.stripe.apiKey);

mongoose.connect(config.mongodbUri);

const server = app.listen(config.port);
```

## 6. KOD DO SKOPIOWANIA

### Kompletny config/env.js

```javascript
require('dotenv').config();

const requiredVars = ['PORT', 'NODE_ENV', 'MONGODB_URI', 'JWT_SECRET'];

requiredVars.forEach(v => {
  if (!process.env[v]) throw new Error(`Missing: ${v}`);
});

module.exports = {
  port: process.env.PORT || 3000,
  nodeEnv: process.env.NODE_ENV || 'development',
  mongodbUri: process.env.MONGODB_URI,
  jwt: {
    secret: process.env.JWT_SECRET,
    expiresIn: process.env.JWT_EXPIRE || '15m'
  }
};
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Setup .env

1. Stwórz .env file
2. Dodaj 5+ zmiennych
3. Załaduj w config/env.js

### Ćwiczenie 2: Użycie w aplikacji

1. Użyj config w app.js
2. Przetestuj różne NODE_ENV
3. Sprawdź error handling

### Ćwiczenie 3: Bezpieczeństwo

1. Stwórz .env.example
2. Dodaj do .gitignore
3. Verify .env NIE w git

## 8. CZĘSTE BŁĘDY

### Błąd 1: .env w git

```bash
# ❌ BŁĄD - .env w git!
git add .env

# ✅ DOBRZE - w .gitignore
.env
```

### Błąd 2: Brakuje .env file

```javascript
// ❌ BŁĄD - process.env.VARIABLE = undefined
console.log(process.env.DB_URL);  // undefined

// ✅ DOBRZE - załaduj dotenv
require('dotenv').config();
```

### Błąd 3: Process.env w kodzie

```javascript
// ❌ BŁĄD - wartość nie zmienia się
const secret = process.env.JWT_SECRET;
// Po zmianie .env, trzeba restart!

// ✅ DOBRZE - load raz
const config = require('./config/env');
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Environment variables (.env)  
✅ Configuration management  
✅ Różne środowiska (dev/test/prod)  
✅ Chrzcić sensitive data  
✅ .gitignore best practices  

## 10. NASTĘPNA LEKCJA

**Lekcja 12.2: Unit Testing (Mocha + Chai)**
- Test structure
- Assertions
- Test runners

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4