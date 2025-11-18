# TYDZIEŃ 11 - DZIEŃ 7: Sesja praktyczna - Auth System with JWT + RBAC

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Budować pełny auth system
- Integrować JWT + RBAC
- Implementować refresh tokens
- Bezpiecznie serwować aplikację
- Deployować auth API

## 2. CZAS POTRZEBNY

**80 minut** (65 min kodowanie + 15 min testing/deployment)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Express + Mongoose ✅
- JWT + bcrypt ✅
- MongoDB Atlas ✅
- Postman ✅

## 4. PROJEKT: Secure Blog API with Auth

Pełny system z:
- Rejestracja i login
- JWT + refresh tokens
- Role-based access (user, moderator, admin)
- Protected routes
- Audit logging
- Best security practices

## 5. KROK PO KROKU

### Struktura

```
auth-api/
├── models/
│   ├── User.js
│   ├── Post.js
│   └── AuditLog.js
├── controllers/
│   ├── authController.js
│   └── postController.js
├── middleware/
│   ├── auth.js
│   ├── authorize.js
│   └── auditLog.js
├── config/
│   └── permissions.js
├── routes/
│   ├── auth.js
│   └── posts.js
├── app.js
└── server.js
```

### Krok 1: Complete User Model

**Plik: `models/User.js`**

```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcrypt');

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true
  },
  
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true
  },
  
  password: {
    type: String,
    required: true,
    select: false
  },
  
  role: {
    type: String,
    enum: ['user', 'moderator', 'admin'],
    default: 'user'
  },
  
  permissions: {
    type: [String],
    default: []
  },
  
  isActive: {
    type: Boolean,
    default: true
  },
  
  lastLogin: Date,
  
  refreshTokens: [{
    token: String,
    expiresAt: Date
  }],
  
  createdAt: {
    type: Date,
    default: Date.now
  }
});

// Pre-save: Hash password
userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  
  try {
    const salt = await bcrypt.genSalt(10);
    this.password = await bcrypt.hash(this.password, salt);
    next();
  } catch (err) {
    next(err);
  }
});

// Instance method: Compare password
userSchema.methods.comparePassword = async function(plainPassword) {
  return await bcrypt.compare(plainPassword, this.password);
};

// Instance method: Add refresh token
userSchema.methods.addRefreshToken = function(token, expiresIn) {
  const expiresAt = new Date(Date.now() + expiresIn);
  this.refreshTokens.push({ token, expiresAt });
  return this.save();
};

// Instance method: Verify refresh token
userSchema.methods.verifyRefreshToken = function(token) {
  return this.refreshTokens.some(rt => rt.token === token && rt.expiresAt > new Date());
};

// Instance method: Remove refresh token
userSchema.methods.removeRefreshToken = function(token) {
  this.refreshTokens = this.refreshTokens.filter(rt => rt.token !== token);
  return this.save();
};

// Instance method: Clean expired tokens
userSchema.methods.cleanExpiredTokens = function() {
  this.refreshTokens = this.refreshTokens.filter(rt => rt.expiresAt > new Date());
  return this.save();
};

// Static method: Find active user
userSchema.statics.findActive = function(query) {
  return this.findOne({ ...query, isActive: true });
};

module.exports = mongoose.model('User', userSchema);
```

### Krok 2: Auth Controller - Complete

**Plik: `controllers/authController.js`**

```javascript
const User = require('../models/User');
const jwt = require('jsonwebtoken');

// REGISTER
exports.register = async (req, res, next) => {
  try {
    const { name, email, password, passwordConfirm } = req.body;
    
    // Validation
    if (!name || !email || !password || !passwordConfirm) {
      return res.status(400).json({
        status: 'error',
        message: 'All fields required'
      });
    }
    
    if (password !== passwordConfirm) {
      return res.status(400).json({
        status: 'error',
        message: 'Passwords do not match'
      });
    }
    
    // Check email
    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(400).json({
        status: 'error',
        message: 'Email already registered'
      });
    }
    
    // Create user
    const user = await User.create({
      name,
      email,
      password
    });
    
    res.status(201).json({
      status: 'success',
      message: 'User registered',
      data: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role
      }
    });
  } catch (err) {
    next(err);
  }
};

// LOGIN
exports.login = async (req, res, next) => {
  try {
    const { email, password } = req.body;
    
    if (!email || !password) {
      return res.status(400).json({
        status: 'error',
        message: 'Email and password required'
      });
    }
    
    // Find user with password
    const user = await User.findOne({ email }).select('+password');
    
    if (!user || !(await user.comparePassword(password))) {
      return res.status(401).json({
        status: 'error',
        message: 'Invalid credentials'
      });
    }
    
    if (!user.isActive) {
      return res.status(403).json({
        status: 'error',
        message: 'User is inactive'
      });
    }
    
    // Generate tokens
    const accessToken = jwt.sign(
      { userId: user._id, email: user.email, role: user.role },
      process.env.JWT_SECRET,
      { expiresIn: '15m' }
    );
    
    const refreshToken = jwt.sign(
      { userId: user._id },
      process.env.JWT_REFRESH_SECRET,
      { expiresIn: '7d' }
    );
    
    // Save refresh token
    await user.addRefreshToken(refreshToken, 7 * 24 * 60 * 60 * 1000);
    
    // Update last login
    user.lastLogin = new Date();
    await user.save();
    
    res.json({
      status: 'success',
      accessToken,
      refreshToken,
      user: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role
      }
    });
  } catch (err) {
    next(err);
  }
};

// REFRESH TOKEN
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
    const decoded = jwt.verify(refreshToken, process.env.JWT_REFRESH_SECRET);
    
    const user = await User.findById(decoded.userId);
    
    if (!user || !user.verifyRefreshToken(refreshToken)) {
      return res.status(401).json({
        status: 'error',
        message: 'Invalid refresh token'
      });
    }
    
    // Generate new access token
    const newAccessToken = jwt.sign(
      { userId: user._id, email: user.email, role: user.role },
      process.env.JWT_SECRET,
      { expiresIn: '15m' }
    );
    
    res.json({
      status: 'success',
      accessToken: newAccessToken
    });
  } catch (err) {
    next(err);
  }
};

// LOGOUT
exports.logout = async (req, res, next) => {
  try {
    const { refreshToken } = req.body;
    
    const user = await User.findById(req.user.userId);
    
    if (refreshToken) {
      await user.removeRefreshToken(refreshToken);
    }
    
    res.json({
      status: 'success',
      message: 'Logged out'
    });
  } catch (err) {
    next(err);
  }
};

// GET PROFILE
exports.getProfile = async (req, res, next) => {
  try {
    const user = await User.findById(req.user.userId);
    
    res.json({
      status: 'success',
      data: {
        id: user._id,
        name: user.name,
        email: user.email,
        role: user.role,
        lastLogin: user.lastLogin
      }
    });
  } catch (err) {
    next(err);
  }
};
```

### Krok 3: Complete Middleware

**Plik: `middleware/auth.js`**

```javascript
const jwt = require('jsonwebtoken');

const protect = (req, res, next) => {
  try {
    const authHeader = req.headers.authorization;
    
    if (!authHeader) {
      return res.status(401).json({
        status: 'error',
        message: 'No token provided'
      });
    }
    
    const token = authHeader.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({
        status: 'error',
        message: 'Invalid token format'
      });
    }
    
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    req.user = {
      userId: decoded.userId,
      email: decoded.email,
      role: decoded.role
    };
    
    next();
  } catch (err) {
    if (err.name === 'TokenExpiredError') {
      return res.status(401).json({
        status: 'error',
        message: 'Token expired'
      });
    }
    
    res.status(401).json({
      status: 'error',
      message: 'Invalid token'
    });
  }
};

module.exports = { protect };
```

**Plik: `middleware/authorize.js`**

```javascript
const { ROLE_PERMISSIONS } = require('../config/permissions');

const authorize = (...allowedRoles) => {
  return (req, res, next) => {
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        status: 'error',
        message: 'Access denied'
      });
    }
    next();
  };
};

const requirePermission = (permission) => {
  return (req, res, next) => {
    const userPermissions = ROLE_PERMISSIONS[req.user.role] || [];
    
    if (!userPermissions.includes(permission)) {
      return res.status(403).json({
        status: 'error',
        message: `Permission '${permission}' required`
      });
    }
    
    next();
  };
};

module.exports = {
  authorize,
  requirePermission
};
```

### Krok 4: Routes

**Plik: `routes/auth.js`**

```javascript
const express = require('express');
const authController = require('../controllers/authController');
const { protect } = require('../middleware/auth');

const router = express.Router();

router.post('/register', authController.register);
router.post('/login', authController.login);
router.post('/refresh', authController.refresh);
router.post('/logout', protect, authController.logout);
router.get('/profile', protect, authController.getProfile);

module.exports = router;
```

**Plik: `routes/posts.js`**

```javascript
const express = require('express');
const { protect } = require('../middleware/auth');
const { authorize, requirePermission } = require('../middleware/authorize');
const { PERMISSIONS, ROLES } = require('../config/permissions');

const router = express.Router();

// Public
router.get('/', async (req, res) => {
  // Wszyscy mogą czytać
});

// Zalogowani
router.post('/', protect, requirePermission(PERMISSIONS.CREATE_POST), async (req, res) => {
  // Tworzenie posta
});

// Moderator/Admin
router.delete('/:id', protect, authorize(ROLES.MODERATOR, ROLES.ADMIN), async (req, res) => {
  // Usuwanie
});

module.exports = router;
```

### Krok 5: Main App

**Plik: `app.js`**

```javascript
const express = require('express');
const mongoose = require('mongoose');
const helmet = require('helmet');
require('dotenv').config();

const authRoutes = require('./routes/auth');
const postRoutes = require('./routes/posts');

const app = express();

// Security
app.use(helmet());
app.use(express.json({ limit: '10kb' }));

// DB
mongoose.connect(process.env.MONGODB_URI);

// Routes
app.use('/api/auth', authRoutes);
app.use('/api/posts', postRoutes);

// Error handler
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.statusCode || 500).json({
    status: 'error',
    message: err.message
  });
});

module.exports = app;
```

## 6. DEPLOYMENT CHECKLIST

```
✅ Hasła zhashowane (bcrypt)
✅ JWT z expiry
✅ Refresh tokens w DB
✅ HTTPS w production
✅ CORS konfiguracja
✅ Rate limiting
✅ Input validation
✅ Error handling
✅ Audit logging
✅ Environment variables
```

## 7. PODSUMOWANIE TYGODNIA 11

Co nauczyłeś się w TYGODNIU 11:

**Lekcja 11.1:**
✅ Hashing haseł (bcrypt)  
✅ Pre-save hooks  
✅ Password comparison  

**Lekcja 11.2:**
✅ JWT tokens  
✅ Token verification  
✅ Refresh tokens  

**Lekcja 11.3:**
✅ Role-based access  
✅ Permissions system  
✅ Authorization middleware  

**Lekcja 11.4 (dzisiaj):**
✅ Pełny auth system  
✅ JWT + RBAC integration  
✅ Production security  

---

**Godzina**: 80 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 11 - AUTENTYKACJA OPANOWANA!

---

**Gratulacje! Opanowałeś kompleksowy auth system!** 🎉