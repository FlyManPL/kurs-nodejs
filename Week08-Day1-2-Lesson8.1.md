# TYDZIEŃ 8 - DZIEŃ 1-2: Middleware zaawansowany

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Rozumieć koncepcję middleware
- Tworzyć custom middleware
- Pracować z middleware na poziomie aplikacji i routera
- Zrozumieć kolejność middleware
- Implementować middleware do logowania i autentykacji

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Express projekt (z Tygodnia 7) ✅
- Postman do testowania ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Middleware - Koncepcja

```javascript
// Middleware to funkcja (req, res, next) => {}
app.use((req, res, next) => {
  // Przetwórz request
  console.log('Żądanie do:', req.path);
  // Przejdź do następnego middleware
  next();
});
```

**Middleware chain:**

```
Request
  ↓
Middleware 1 → next()
  ↓
Middleware 2 → next()
  ↓
Route handler
  ↓
Response
```

### 4.2 Typy Middleware

```javascript
// 1. Application-level (dla wszystkich tras)
app.use(express.json());
app.use(logger);

// 2. Router-level (dla konkretnego routera)
const router = express.Router();
router.use(authenticate);

// 3. Error-handling (4 parametry!)
app.use((err, req, res, next) => {});

// 4. Built-in
app.use(express.static('public'));

// 5. Third-party
app.use(cors());
```

### 4.3 Parametry

```javascript
// req - request object
req.method          // HTTP method
req.path           // URL path
req.query          // Query parameters
req.body           // Body (need parser)
req.headers        // HTTP headers
req.params         // Path parameters

// res - response object
res.send()         // Send response
res.json()         // Send JSON

// next - callback do następnego middleware
next()             // Przejdź dalej
next(err)          // Przejdź do error handler
```

### 4.4 Kolejność - WAŻNE!

```javascript
// ❌ BŁĄD - Specificzne po generycznym
app.use(logger);
app.get('/admin', authenticate);  // logger zadziała zawsze!

// ✅ DOBRZE - Specificzne PRZED generycznym
app.get('/admin', authenticate);
app.use(logger);  // catchall
```

## 5. KROK PO KROKU

### Krok 1: Setup

```bash
mkdir express-middleware
cd express-middleware

npm init -y
npm install express cors
npm install -D nodemon

code .
```

### Krok 2: package.json

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

### Krok 3: Custom Middleware - Logger

**Plik: `app.js`**

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.use(express.json());

// ========================================
// CUSTOM MIDDLEWARE - Logger
// ========================================

// Middleware do logowania wszystkich żądań
app.use((req, res, next) => {
  const timestamp = new Date().toISOString();
  console.log(`[${timestamp}] ${req.method} ${req.path}`);
  
  // Przejdź do następnego middleware
  next();
});

// ========================================
// ROUTES
// ========================================

app.get('/', (req, res) => {
  res.json({ message: 'Home' });
});

app.get('/users', (req, res) => {
  res.json({ users: [{ id: 1, name: 'John' }] });
});

app.listen(PORT, () => {
  console.log(`🚀 http://localhost:${PORT}`);
});
```

**Test:**

```bash
npm run dev

# W przeglądarce: http://localhost:3000/users
# Output: [2025-11-18T00:00:00.000Z] GET /users
```

### Krok 4: Request/Response logging

**Plik: `app.js`** - Rozszerz middleware:

```javascript
// Advanced logger
app.use((req, res, next) => {
  const start = Date.now();
  
  // Nasłuchuj na zakończenie response
  res.on('finish', () => {
    const duration = Date.now() - start;
    const status = res.statusCode;
    
    // Kolor w zależności od statusu
    const color = status >= 400 ? '❌' : '✅';
    
    console.log(
      `${color} [${new Date().toISOString()}] ` +
      `${req.method} ${req.path} - ` +
      `${status} (${duration}ms)`
    );
  });
  
  next();
});
```

### Krok 5: Middleware na poziomie routera

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// ROUTER-LEVEL MIDDLEWARE
// ========================================

const router = express.Router();

// Middleware tylko dla tego routera
router.use((req, res, next) => {
  console.log('🔐 Auth middleware (router-level)');
  next();
});

// Routes w routerze
router.get('/profile', (req, res) => {
  res.json({ profile: 'Your profile' });
});

router.post('/settings', (req, res) => {
  res.json({ message: 'Settings saved' });
});

// Montuj router
app.use('/api', router);

// http://localhost:3000/api/profile
```

### Krok 6: Middleware dla konkretnych tras

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// MIDDLEWARE DLA KONKRETNYCH TRAS
// ========================================

// Middleware tylko dla jednej trasy
app.get('/protected', (req, res, next) => {
  console.log('🔒 Checking authorization...');
  next();
}, (req, res) => {
  res.json({ message: 'Protected data' });
});

// Wielokrotne middleware
const authenticate = (req, res, next) => {
  console.log('Authenticate middleware');
  next();
};

const authorize = (req, res, next) => {
  console.log('Authorize middleware');
  next();
};

app.post('/admin', authenticate, authorize, (req, res) => {
  res.json({ message: 'Admin action' });
});

// http://localhost:3000/admin
```

### Krok 7: Authentication Middleware

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// AUTENTYKACJA
// ========================================

// Symuluj bazę userów
const users = [
  { id: 1, username: 'admin', password: 'admin123' }
];

// Middleware do autentykacji
const authenticate = (req, res, next) => {
  const { username, password } = req.body;
  
  if (!username || !password) {
    return res.status(401).json({ error: 'Credentials required' });
  }
  
  const user = users.find(u => 
    u.username === username && u.password === password
  );
  
  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }
  
  // Dodaj user do request
  req.user = user;
  next();
};

app.post('/login', authenticate, (req, res) => {
  res.json({
    message: 'Login successful',
    user: req.user
  });
});

// POST /login
// Body: { "username": "admin", "password": "admin123" }
```

### Krok 8: Error Handling Middleware

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// ERROR HANDLING
// ========================================

// Endpoint do testowania błędu
app.get('/error', (req, res, next) => {
  const err = new Error('💥 Test error!');
  err.status = 500;
  next(err);  // Przejdź do error handler
});

// Error handling middleware (MUSI być na końcu!)
app.use((err, req, res, next) => {
  console.error('❌ Error:', err.message);
  
  const status = err.status || 500;
  res.status(status).json({
    error: {
      message: err.message,
      status: status
    }
  });
});

// 404 handler (OSTATNI!)
app.use((req, res) => {
  res.status(404).json({ error: 'Not found' });
});
```

### Krok 9: Conditional Middleware

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// CONDITIONAL MIDDLEWARE
// ========================================

// Middleware tylko dla GET
app.get('*', (req, res, next) => {
  console.log('GET middleware');
  next();
});

// Middleware tylko dla POST
app.post('*', (req, res, next) => {
  console.log('POST middleware');
  next();
});

// Middleware dla ścieżek zawierających /api/
app.use('/api/*', (req, res, next) => {
  console.log('API middleware');
  next();
});

// Middleware dla wielu ścieżek
app.use(['/admin', '/settings'], (req, res, next) => {
  console.log('Admin area middleware');
  next();
});
```

### Krok 10: Middleware z parametrami

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// MIDDLEWARE FACTORY
// ========================================

// Middleware generator
const authRequired = (role) => {
  return (req, res, next) => {
    if (req.user && req.user.role === role) {
      next();
    } else {
      res.status(403).json({ error: 'Forbidden' });
    }
  };
};

// Usage
app.get('/admin-only', authRequired('admin'), (req, res) => {
  res.json({ message: 'Admin content' });
});

// Logging middleware z level
const logLevel = (level) => {
  return (req, res, next) => {
    console.log(`[${level}] ${req.method} ${req.path}`);
    next();
  };
};

app.use(logLevel('INFO'));
```

## 6. KOD DO SKOPIOWANIA

### Kompletny Middleware Stack

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Logger
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    console.log(`${req.method} ${req.path} - ${Date.now() - start}ms`);
  });
  next();
});

// Authenticate middleware
const authenticate = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'No token' });
  req.token = token;
  next();
};

// Routes
app.get('/public', (req, res) => {
  res.json({ message: 'Public' });
});

app.get('/protected', authenticate, (req, res) => {
  res.json({ message: 'Protected', token: req.token });
});

// Error handler
app.use((err, req, res, next) => {
  res.status(err.status || 500).json({ error: err.message });
});

// 404
app.use((req, res) => {
  res.status(404).json({ error: 'Not found' });
});

app.listen(3000);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Logger Middleware

Stwórz middleware które:
- Loguje timestamp
- Loguje metody HTTP
- Loguje ścieżkę
- Loguje czas odpowiedzi

### Ćwiczenie 2: Authentication

Stwórz middleware które:
- Sprawdza header Authorization
- Weryfikuje token
- Dodaje user do req

### Ćwiczenie 3: Rate Limiting

Stwórz middleware które:
- Liczy requesty per IP
- Blokuje po 10 requestach w minutę

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie next()

```javascript
// ❌ BŁĄD - middleware się nie kończy
app.use((req, res) => {
  console.log('test');
  // Zapomniał next()!
});

// ✅ DOBRZE
app.use((req, res, next) => {
  console.log('test');
  next();
});
```

### Błąd 2: next() zamiast return

```javascript
// ❌ BŁĄD
app.use((req, res, next) => {
  if (!token) {
    res.status(401).json({ error: 'No token' });
  }
  next();  // Wykonuje się zawsze!
});

// ✅ DOBRZE
app.use((req, res, next) => {
  if (!token) {
    return res.status(401).json({ error: 'No token' });
  }
  next();
});
```

### Błąd 3: Error middleware z 3 parametrami

```javascript
// ❌ BŁĄD - tylko 3 parametry = zwykły middleware
app.use((err, req, res) => {
  res.json({ error: err });
});

// ✅ DOBRZE - 4 parametry = error middleware!
app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});
```

### Błąd 4: next(err) zamiast throw

```javascript
// ❌ BŁĄD - throw nie wejdzie do error handler
app.get('/', (req, res, next) => {
  throw new Error('Oops');
});

// ✅ DOBRZE
app.get('/', (req, res, next) => {
  next(new Error('Oops'));
});
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Middleware koncepcja - (req, res, next) => {}  
✅ Application-level middleware  
✅ Router-level middleware  
✅ Error-handling middleware (4 parametry)  
✅ Kolejność middleware - WAŻNA!  
✅ Custom middleware do logowania i autentykacji  

## 10. NASTĘPNA LEKCJA

**Lekcja 8.2: Router i modularna struktura**
- `express.Router()`
- Montowanie routerów
- Separacja na moduły
- Namespace routes

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4