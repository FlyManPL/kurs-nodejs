# TYDZIEŃ 13 - DZIEŃ 5-6: Rate Limiting i API Protection

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Implementować rate limiting
- Chrzcić API przed atakami
- Używać Redis do rate limiting
- Implementować throttling
- Monitorować użycie API

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Express ✅
- express-rate-limit (npm install express-rate-limit) ✅
- Redis (npm install redis) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Czemu Rate Limiting?

```
Scenariusz bez rate limiting:
- Attacker wysyła 1000 requests/sec
- API się zawalił, wasi użytkownicy nie mogą używać
- DDoS atak udany!

Scenariusz z rate limiting:
- Attacker wysyła 1000 requests/sec
- Request 101+ jest blokowany: 429 Too Many Requests
- API działa normalnie dla innych użytkowników
```

### 4.2 Rate Limit Strategies

```
1. Fixed window (pro-rata):
   - 100 requests per minute
   - Licznik resetuje się co minutę

2. Sliding window:
   - Bardziej precyzyjny
   - Licznik przesuwający się w czasie

3. Token bucket:
   - Tokeny regenerują się
   - Burst-friendly
```

### 4.3 HTTP Status 429

```javascript
// Rate limit exceeded
429 Too Many Requests
Retry-After: 60  // Spróbuj za 60 sekund
```

## 5. KROK PO KROKU

### Krok 1: Instalacja

```bash
npm install express-rate-limit
npm install redis  # Opcjonalnie, dla zaawansowanego
```

### Krok 2: Basic Rate Limiting

**Plik: `middleware/rateLimiter.js`**

```javascript
const rateLimit = require('express-rate-limit');

// ========================================
// GENERAL LIMITER
// ========================================
const generalLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minut
  max: 100,                   // 100 requests max
  message: 'Too many requests, please try again later',
  standardHeaders: true,      // Zwróć info w headers
  legacyHeaders: false,       // Wyłącz stare headery
  // skip: (req) => req.user?.isAdmin,  // Skip dla admins
  // keyGenerator: (req) => req.user?.id  // Custom key
});

// ========================================
// STRICT LIMITER - logowanie
// ========================================
const strictLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,  // Tylko 5 żądań
  skipSuccessfulRequests: true,  // Nie liczy successful (2xx)
  skipFailedRequests: false       // Liczy failed (4xx, 5xx)
});

// ========================================
// LOGIN LIMITER - brute force protection
// ========================================
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  skipSuccessfulRequests: true,  // Reset po successful login
  message: 'Too many login attempts, try again after 15 minutes'
});

// ========================================
// CREATE LIMITER - chrzcić posting
// ========================================
const createLimiter = rateLimit({
  windowMs: 60 * 60 * 1000,  // 1 godzina
  max: 10,                    // 10 postów na godzinę
  message: 'Too many posts created, try again later'
});

module.exports = {
  generalLimiter,
  strictLimiter,
  loginLimiter,
  createLimiter
};
```

### Krok 3: Stosowanie Rate Limiters

**Plik: `app.js`**

```javascript
const express = require('express');
const {
  generalLimiter,
  loginLimiter,
  createLimiter
} = require('./middleware/rateLimiter');

const app = express();

// ========================================
// GENERAL LIMITER - dla całej aplikacji
// ========================================
app.use('/api/', generalLimiter);

// ========================================
// AUTH ROUTES - strict limiter
// ========================================
app.post('/api/auth/login', loginLimiter, (req, res) => {
  // Login logic
});

app.post('/api/auth/register', loginLimiter, (req, res) => {
  // Register logic
});

// ========================================
// CREATE ROUTES - custom limiter
// ========================================
app.post('/api/posts', createLimiter, (req, res) => {
  // Create post
});

app.post('/api/comments', createLimiter, (req, res) => {
  // Create comment
});

module.exports = app;
```

### Krok 4: Advanced - Custom Key Generator

```javascript
const rateLimit = require('express-rate-limit');

// ========================================
// IP + User ID - bardziej precyzyjne
// ========================================
const advancedLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  
  // Custom key - combine IP + userID
  keyGenerator: (req) => {
    // Dla zalogowanych: user ID
    // Dla niezalogowanych: IP address
    return req.user?.id || req.ip;
  },
  
  // Custom handler
  handler: (req, res) => {
    res.status(429).json({
      status: 'error',
      message: 'Too many requests',
      retryAfter: req.rateLimit.resetTime
    });
  },
  
  // Skip określonych żądań
  skip: (req) => {
    // Nie limituj healthcheck
    return req.path === '/health';
  }
});

module.exports = advancedLimiter;
```

### Krok 5: Redis Rate Limiting (zaawansowany)

**Plik: `middleware/redisRateLimiter.js`**

```javascript
const rateLimit = require('express-rate-limit');
const RedisStore = require('rate-limit-redis');
const redis = require('redis');

// Stwórz Redis client
const redisClient = redis.createClient({
  host: process.env.REDIS_HOST || 'localhost',
  port: process.env.REDIS_PORT || 6379
});

// ========================================
// REDIS RATE LIMITER
// ========================================
const redisLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient,
    prefix: 'rl:'  // Key prefix
  }),
  windowMs: 15 * 60 * 1000,
  max: 100,
  
  // Custom key for Redis
  keyGenerator: (req) => req.user?.id || req.ip
});

module.exports = redisLimiter;
```

### Krok 6: Different Limits per Role

```javascript
const rateLimit = require('express-rate-limit');

const createRateLimiter = (max, windowMs) => {
  return rateLimit({
    windowMs,
    max,
    keyGenerator: (req) => req.user?.id || req.ip
  });
};

// ========================================
// DIFERENTES LIMITERS FOR DIFFERENT ROLES
// ========================================

// Free tier - 10 requests per hour
const freeTierLimiter = createRateLimiter(10, 60 * 60 * 1000);

// Pro tier - 100 requests per hour
const proTierLimiter = createRateLimiter(100, 60 * 60 * 1000);

// Admin - no limit
const adminLimiter = (req, res, next) => {
  if (req.user?.role === 'admin') {
    return next();
  }
  return req.user?.tier === 'pro' 
    ? proTierLimiter(req, res, next)
    : freeTierLimiter(req, res, next);
};

module.exports = { freeTierLimiter, proTierLimiter, adminLimiter };
```

### Krok 7: Custom Rate Limit Headers

```javascript
const rateLimit = require('express-rate-limit');

const customLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  
  // Custom headers
  standardHeaders: true,  // Return RateLimit-* headers
  
  // Format custom headers
  onLimitReached: (req, res, options) => {
    console.log(`Rate limit reached for ${req.ip}`);
  }
});

// Response headers (automatic):
// RateLimit-Limit: 100
// RateLimit-Remaining: 99
// RateLimit-Reset: 1234567890
```

### Krok 8: Bypass Rate Limiting

```javascript
const rateLimit = require('express-rate-limit');

const smartLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  
  // Skip dla określonych IPs
  skip: (req) => {
    const whitelist = ['127.0.0.1', '::1'];  // localhost
    return whitelist.includes(req.ip);
  },
  
  // Lub skip dla admins
  // skip: (req) => req.user?.role === 'admin'
});

module.exports = smartLimiter;
```

### Krok 9: Rate Limit Storage

```javascript
const rateLimit = require('express-rate-limit');

// IN-MEMORY (domyślny, nie skaluje się!)
const memoryLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100
  // Używa domyślnego in-memory store
});

// REDIS (skaluje się do wielu serwerów)
const redisLimiter = rateLimit({
  store: new RedisStore({
    client: redisClient
  }),
  windowMs: 15 * 60 * 1000,
  max: 100
});

// MemoryStore vs RedisStore:
// MemoryStore - ok dla single server
// RedisStore - lepsze dla distributed systems
```

### Krok 10: Dokumentacja Rate Limits

```javascript
// API Documentation
/**
 * GET /api/posts
 * 
 * Rate Limits:
 * - 100 requests per 15 minutes (general)
 * - 10 POST per hour (create)
 * 
 * Response Headers:
 * - RateLimit-Limit: 100
 * - RateLimit-Remaining: 99
 * - RateLimit-Reset: timestamp
 * 
 * Error Response (429):
 * {
 *   "status": "error",
 *   "message": "Too many requests",
 *   "retryAfter": 300
 * }
 */
```

## 6. KOD DO SKOPIOWANIA

### Kompletny Setup

```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 min
  max: 100,
  standardHeaders: true
});

app.use('/api/', limiter);
app.post('/api/auth/login', 
  rateLimit({ windowMs: 15 * 60 * 1000, max: 5 }),
  loginHandler
);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Basic Rate Limiting

1. Dodaj rate limiter do API
2. Testuj limit w Postmanie
3. Sprawdź headers

### Ćwiczenie 2: Login Protection

1. Strict limiter dla login
2. Test brute force
3. Reset po success

### Ćwiczenie 3: Advanced

1. Redis rate limiter
2. Role-based limits
3. Custom key generator

## 8. CZĘSTE BŁĘDY

### Błąd 1: Limiter przed auth

```javascript
// ❌ BŁĄD - limituje po IP, nie per user
app.use(rateLimiter);
app.use(auth);

// ✅ DOBRZE - limituje per user
app.use(auth);
app.use(rateLimiter);
```

### Błąd 2: Limiter na localhost

```javascript
// ❌ BŁĄD - all requests from localhost get same limit
const limiter = rateLimit({ max: 100 });

// ✅ DOBRZE - skip localhost
const limiter = rateLimit({
  skip: req => req.ip === '127.0.0.1'
});
```

### Błąd 3: In-memory dla wielu serwerów

```javascript
// ❌ BŁĄD - każdy server ma własny counter
// Server 1: 50 reqs, Server 2: 50 reqs
// Total: 100 reqs (powinno być limited!)

// ✅ DOBRZE - używaj Redis
// Jeden shared counter dla wszystkich serwerów
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Rate limiting basics  
✅ Different limiter strategies  
✅ Redis-based limiting  
✅ Custom key generators  
✅ Role-based limits  

## 10. NASTĘPNA LEKCJA

**Lekcja 13.4: Sesja praktyczna**
- Complete production API
- Validacja + Pagination + Rate limiting
- Security best practices

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7