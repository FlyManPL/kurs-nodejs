# TYDZIEŃ 11 - DZIEŃ 3-4: JWT Authentication

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć JSON Web Tokens
- Weryfikować tokeny
- Implementować protected routes
- Obsługiwać token expiry
- Refreshować tokeny

## 2. CZAS POTRZEBNY

**55 minut** (10 min teoria + 45 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Express ✅
- Mongoose ✅
- jsonwebtoken (npm install jsonwebtoken) ✅
- dotenv ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 JWT Struktura

```
Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiI2MjMifQ.TJVA95

Header.Payload.Signature

1. HEADER: {"alg": "HS256", "typ": "JWT"}
2. PAYLOAD: {"userId": "623", "email": "john@example.com"}
3. SIGNATURE: HMAC(Header + Payload, secret)
```

### 4.2 Token Flow

```
Client                  Server
  │                       │
  ├─── POST /login ───────>
  |     (email, password)  │
  |                   [Verify password]
  <─── JWT Token ────────┤
  |                       │
  ├─ GET /profile ───────>
  |  + Authorization: Bearer <JWT>
  |                   [Verify JWT]
  <─── User Data ────────┤
```

### 4.3 Types of Tokens

```javascript
// ACCESS TOKEN - short-lived (15 min)
const accessToken = jwt.sign(
  { userId: user._id },
  process.env.JWT_SECRET,
  { expiresIn: '15m' }
);

// REFRESH TOKEN - long-lived (7 days)
const refreshToken = jwt.sign(
  { userId: user._id },
  process.env.JWT_REFRESH_SECRET,
  { expiresIn: '7d' }
);
```

## 5. KROK PO KROKU

### Krok 1: Instalacja JWT

```bash
npm install jsonwebtoken
```

### Krok 2: .env File

```env
MONGODB_URI=mongodb+srv://...
JWT_SECRET=super_secret_key_min_32_characters_long
JWT_REFRESH_SECRET=refresh_secret_min_32_chars
JWT_EXPIRE=15m
JWT_REFRESH_EXPIRE=7d
```

### Krok 3: Auth Utils

**Plik: `utils/jwt.js`**

```javascript
const jwt = require('jsonwebtoken');

// Generate access token
const generateAccessToken = (userId) => {
  return jwt.sign(
    { userId },
    process.env.JWT_SECRET,
    { expiresIn: process.env.JWT_EXPIRE || '15m' }
  );
};

// Generate refresh token
const generateRefreshToken = (userId) => {
  return jwt.sign(
    { userId },
    process.env.JWT_REFRESH_SECRET,
    { expiresIn: process.env.JWT_REFRESH_EXPIRE || '7d' }
  );
};

// Generate both tokens
const generateTokens = (userId) => {
  return {
    accessToken: generateAccessToken(userId),
    refreshToken: generateRefreshToken(userId)
  };
};

// Verify access token
const verifyAccessToken = (token) => {
  try {
    return jwt.verify(token, process.env.JWT_SECRET);
  } catch (err) {
    throw new Error('Invalid or expired token');
  }
};

// Verify refresh token
const verifyRefreshToken = (token) => {
  try {
    return jwt.verify(token, process.env.JWT_REFRESH_SECRET);
  } catch (err) {
    throw new Error('Invalid or expired refresh token');
  }
};

module.exports = {
  generateAccessToken,
  generateRefreshToken,
  generateTokens,
  verifyAccessToken,
  verifyRefreshToken
};
```

### Krok 4: Auth Middleware

**Plik: `middleware/auth.js`**

```javascript
const { verifyAccessToken } = require('../utils/jwt');

const protect = (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    
    if (!authHeader) {
      return res.status(401).json({
        status: 'error',
        message: 'No token provided'
      });
    }
    
    // Bearer <token>
    const token = authHeader.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({
        status: 'error',
        message: 'Invalid token format'
      });
    }
    
    // Verify token
    const decoded = verifyAccessToken(token);
    req.userId = decoded.userId;
    
    next();
  } catch (err) {
    res.status(401).json({
      status: 'error',
      message: err.message
    });
  }
};

module.exports = { protect };
```

### Krok 5: Auth Controller Updated

**Plik: `controllers/authController.js`** - Update:

```javascript
const User = require('../models/User');
const { generateTokens } = require('../utils/jwt');

exports.login = async (req, res, next) => {
  try {
    const { email, password } = req.body;
    
    if (!email || !password) {
      return res.status(400).json({
        status: 'error',
        message: 'Email and password required'
      });
    }
    
    const user = await User.findOne({ email }).select('+password');
    
    if (!user || !(await user.comparePassword(password))) {
      return res.status(401).json({
        status: 'error',
        message: 'Invalid credentials'
      });
    }
    
    // Generate tokens
    const { accessToken, refreshToken } = generateTokens(user._id);
    
    // Save refresh token to DB (optional but recommended)
    user.refreshToken = refreshToken;
    await user.save();
    
    res.json({
      status: 'success',
      accessToken,
      refreshToken,
      user: user.toJSON()
    });
  } catch (err) {
    next(err);
  }
};

exports.logout = async (req, res, next) => {
  try {
    const user = await User.findById(req.userId);
    user.refreshToken = null;
    await user.save();
    
    res.json({
      status: 'success',
      message: 'Logged out'
    });
  } catch (err) {
    next(err);
  }
};
```

### Krok 6: Refresh Token Endpoint

**Plik: `controllers/authController.js`** - Dodaj:

```javascript
const { verifyRefreshToken, generateTokens } = require('../utils/jwt');

exports.refresh = async (req, res, next) => {
  try {
    const { refreshToken } = req.body;
    
    if (!refreshToken) {
      return res.status(400).json({
        status: 'error',
        message: 'Refresh token required'
      });
    }
    
    // Verify refresh token
    const decoded = verifyRefreshToken(refreshToken);
    
    const user = await User.findById(decoded.userId);
    
    if (!user || user.refreshToken !== refreshToken) {
      return res.status(401).json({
        status: 'error',
        message: 'Invalid refresh token'
      });
    }
    
    // Generate new access token
    const tokens = generateTokens(user._id);
    user.refreshToken = tokens.refreshToken;
    await user.save();
    
    res.json({
      status: 'success',
      accessToken: tokens.accessToken,
      refreshToken: tokens.refreshToken
    });
  } catch (err) {
    next(err);
  }
};
```

### Krok 7: Routes

**Plik: `routes/auth.js`** - Update:

```javascript
const express = require('express');
const authController = require('../controllers/authController');
const { protect } = require('../middleware/auth');

const router = express.Router();

router.post('/register', authController.register);
router.post('/login', authController.login);
router.post('/refresh', authController.refresh);
router.post('/logout', protect, authController.logout);

module.exports = router;
```

### Krok 8: Protected Routes Example

**Plik: `routes/users.js`**

```javascript
const express = require('express');
const { protect } = require('../middleware/auth');

const router = express.Router();

// Public route
router.get('/:id', async (req, res) => {
  // Accessible to everyone
});

// Protected route
router.get('/profile/me', protect, async (req, res) => {
  // Only with valid JWT
  const user = await User.findById(req.userId);
  res.json({ status: 'success', data: user });
});

module.exports = router;
```

### Krok 9: Role-based Middleware

**Plik: `middleware/role.js`**

```javascript
const authorize = (...roles) => {
  return (req, res, next) => {
    User.findById(req.userId).then(user => {
      if (!user || !roles.includes(user.role)) {
        return res.status(403).json({
          status: 'error',
          message: 'Access denied'
        });
      }
      next();
    });
  };
};

module.exports = { authorize };
```

**Usage:**

```javascript
router.delete('/users/:id', protect, authorize('admin'), (req, res) => {
  // Only admin can delete
});
```

### Krok 10: Testing JWT

**Postman:**

```
1. REGISTER
   POST /api/auth/register
   {
     "name": "John",
     "email": "john@example.com",
     "password": "pass123",
     "passwordConfirm": "pass123"
   }

2. LOGIN
   POST /api/auth/login
   {
     "email": "john@example.com",
     "password": "pass123"
   }
   Response:
   {
     "accessToken": "eyJ...",
     "refreshToken": "eyJ..."
   }

3. PROTECTED ROUTE
   GET /api/profile/me
   Header: Authorization: Bearer eyJ...

4. REFRESH
   POST /api/auth/refresh
   {
     "refreshToken": "eyJ..."
   }
```

## 6. KOD DO SKOPIOWANIA

### Kompletny JWT Setup

```javascript
// utils/jwt.js
const jwt = require('jsonwebtoken');

const generateTokens = (userId) => ({
  accessToken: jwt.sign(
    { userId },
    process.env.JWT_SECRET,
    { expiresIn: '15m' }
  ),
  refreshToken: jwt.sign(
    { userId },
    process.env.JWT_REFRESH_SECRET,
    { expiresIn: '7d' }
  )
});

// middleware/auth.js
const protect = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({ error: 'No token' });
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.userId = decoded.userId;
    next();
  } catch (err) {
    res.status(401).json({ error: 'Invalid token' });
  }
};

module.exports = { protect };
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: JWT Generation

1. Stwórz tokens
2. Decode w jwt.io
3. Sprawdź payload

### Ćwiczenie 2: Protected Routes

1. Stwórz protected endpoint
2. Testuj bez tokenu (401)
3. Testuj z tokenem (200)

### Ćwiczenie 3: Refresh Tokens

1. Wdróż refresh endpoint
2. Test token expiry
3. Refresh i pobierz nowy

## 8. CZĘSTE BŁĘDY

### Błąd 1: Brakuje "Bearer"

```javascript
// ❌ BŁĄD
const token = authHeader.split(' ')[0];

// ✅ DOBRZE
const token = authHeader.split(' ')[1];  // [0] = 'Bearer'
```

### Błąd 2: Secret w kodzie

```javascript
// ❌ BŁĄD
const secret = 'my-secret-key';

// ✅ DOBRZE
const secret = process.env.JWT_SECRET;
```

### Błąd 3: Przechowanie access token w refresh

```javascript
// ❌ BŁĄD - short-lived token przechowywany długo
user.accessToken = token;

// ✅ DOBRZE - refresh token w DB
user.refreshToken = token;
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ JWT struktura  
✅ Tworzenie tokenów  
✅ Weryfikacja tokenów  
✅ Protected routes  
✅ Refresh tokens  

## 10. NASTĘPNA LEKCJA

**Lekcja 11.3: Role-based Access Control**
- Hierarchia ról
- Permissions
- Advanced authorization

---

**Godzina**: 55 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6