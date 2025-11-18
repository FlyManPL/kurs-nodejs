# TYDZIEŃ 11 - DZIEŃ 5-6: Role-based Access Control (RBAC)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Implementować role-based access
- Tworzyć permission system
- Używać middleware do autoryzacji
- Budować hierarchie ról
- Obsługiwać forbidden access

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Express ✅
- Mongoose ✅
- jsonwebtoken ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Role vs Permission

```javascript
// ROLE - Co użytkownik jest
const roles = ['user', 'moderator', 'admin'];

// PERMISSION - Co użytkownik może robić
const permissions = {
  'read_post': ['user', 'moderator', 'admin'],
  'write_post': ['moderator', 'admin'],
  'delete_user': ['admin'],
  'ban_user': ['moderator', 'admin']
};
```

### 4.2 Hierarchia Ról

```
admin (wszystko)
  ↓
moderator (zarządza treścią)
  ↓
user (czyta, komentuje)
```

### 4.3 Token z Role

```javascript
const token = jwt.sign({
  userId: user._id,
  email: user.email,
  role: user.role  // ← Ważne!
}, secret);
```

## 5. KROK PO KROKU

### Krok 1: User Model z Role

**Plik: `models/User.js`** - Update:

```javascript
const userSchema = new mongoose.Schema({
  name: String,
  email: String,
  password: String,
  
  // ========================================
  // ROLE-BASED ACCESS
  // ========================================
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
  
  createdAt: { type: Date, default: Date.now }
});

module.exports = mongoose.model('User', userSchema);
```

### Krok 2: Permission Constants

**Plik: `config/permissions.js`**

```javascript
const ROLES = {
  USER: 'user',
  MODERATOR: 'moderator',
  ADMIN: 'admin'
};

const PERMISSIONS = {
  // Posts
  CREATE_POST: 'create_post',
  READ_POST: 'read_post',
  UPDATE_POST: 'update_post',
  DELETE_POST: 'delete_post',
  
  // Users
  READ_USER: 'read_user',
  UPDATE_USER: 'update_user',
  DELETE_USER: 'delete_user',
  BAN_USER: 'ban_user',
  
  // Comments
  CREATE_COMMENT: 'create_comment',
  DELETE_COMMENT: 'delete_comment',
  
  // Settings
  MANAGE_SETTINGS: 'manage_settings'
};

// Mapowanie: role → permissions
const ROLE_PERMISSIONS = {
  [ROLES.USER]: [
    PERMISSIONS.CREATE_POST,
    PERMISSIONS.READ_POST,
    PERMISSIONS.CREATE_COMMENT,
    PERMISSIONS.READ_USER
  ],
  
  [ROLES.MODERATOR]: [
    ...[], // Wszystkie user permissions
    PERMISSIONS.UPDATE_POST,
    PERMISSIONS.DELETE_COMMENT,
    PERMISSIONS.BAN_USER
  ],
  
  [ROLES.ADMIN]: [
    // Wszystkie permissions
    ...Object.values(PERMISSIONS)
  ]
};

module.exports = {
  ROLES,
  PERMISSIONS,
  ROLE_PERMISSIONS
};
```

### Krok 3: Auth Middleware z Role

**Plik: `middleware/auth.js`** - Update:

```javascript
const jwt = require('jsonwebtoken');

// Weryfikuj token i pobierz user data
const protect = (req, res, next) => {
  try {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
      return res.status(401).json({
        status: 'error',
        message: 'No token provided'
      });
    }
    
    // Verify i dekoduj token
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    
    // Zapisz do request
    req.user = {
      userId: decoded.userId,
      email: decoded.email,
      role: decoded.role
    };
    
    next();
  } catch (err) {
    res.status(401).json({
      status: 'error',
      message: 'Invalid token'
    });
  }
};

module.exports = { protect };
```

### Krok 4: Authorization Middleware

**Plik: `middleware/authorize.js`**

```javascript
const { ROLE_PERMISSIONS } = require('../config/permissions');

// Middleware: Sprawdzaj role
const authorize = (...allowedRoles) => {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        status: 'error',
        message: 'Authentication required'
      });
    }
    
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        status: 'error',
        message: 'Access denied - insufficient permissions'
      });
    }
    
    next();
  };
};

// Middleware: Sprawdzaj konkretną permission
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

// Middleware: Admin only
const adminOnly = (req, res, next) => {
  if (req.user.role !== 'admin') {
    return res.status(403).json({
      status: 'error',
      message: 'Admin access required'
    });
  }
  next();
};

module.exports = {
  authorize,
  requirePermission,
  adminOnly
};
```

### Krok 5: Routes z Authorization

**Plik: `routes/posts.js`**

```javascript
const express = require('express');
const { protect } = require('../middleware/auth');
const { authorize, requirePermission, adminOnly } = require('../middleware/authorize');
const { ROLES, PERMISSIONS } = require('../config/permissions');

const router = express.Router();

// Public
router.get('/', (req, res) => {
  // Wszyscy mogą czytać
});

// Tylko zalogowani
router.post('/', protect, requirePermission(PERMISSIONS.CREATE_POST), (req, res) => {
  // Tworzenie posta
});

// Tylko moderator i admin
router.delete('/:id', protect, authorize(ROLES.MODERATOR, ROLES.ADMIN), (req, res) => {
  // Usuwanie posta
});

// Tylko admin
router.patch('/:id/feature', protect, adminOnly, (req, res) => {
  // Feature post
});

module.exports = router;
```

**Plik: `routes/users.js`**

```javascript
const router = express.Router();
const { protect } = require('../middleware/auth');
const { adminOnly, authorize } = require('../middleware/authorize');
const { ROLES } = require('../config/permissions');

// Admin: Pobierz wszystkich userów
router.get('/', protect, adminOnly, async (req, res) => {
  const users = await User.find().select('-password');
  res.json(users);
});

// Admin: Zbanuj usera
router.post('/:id/ban', protect, adminOnly, async (req, res) => {
  const user = await User.findByIdAndUpdate(req.params.id, {
    isActive: false
  });
  res.json({ status: 'success', data: user });
});

// Moderator/Admin: Usunięcie komentarza
router.delete('/comments/:id', protect, authorize(ROLES.MODERATOR, ROLES.ADMIN), 
  async (req, res) => {
    // ...
  }
);

module.exports = router;
```

### Krok 6: JWT z Role

**Plik: `controllers/authController.js`** - Update:

```javascript
const { generateTokens } = require('../utils/jwt');

exports.login = async (req, res, next) => {
  try {
    const { email, password } = req.body;
    
    const user = await User.findOne({ email }).select('+password');
    
    if (!user || !(await user.comparePassword(password))) {
      return res.status(401).json({
        status: 'error',
        message: 'Invalid credentials'
      });
    }
    
    // Include role w tokenach
    const tokens = jwt.sign(
      {
        userId: user._id,
        email: user.email,
        role: user.role  // ← Important!
      },
      process.env.JWT_SECRET,
      { expiresIn: '15m' }
    );
    
    res.json({
      status: 'success',
      accessToken: tokens,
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
```

### Krok 7: Dynamic Permission Check

**Plik: `middleware/authorize.js`** - Dodaj:

```javascript
const User = require('../models/User');

// Sprawdzaj custom permissions z bazy
const checkUserPermission = (requiredPermission) => {
  return async (req, res, next) => {
    try {
      const user = await User.findById(req.user.userId);
      
      if (!user || !user.isActive) {
        return res.status(403).json({
          status: 'error',
          message: 'User not active'
        });
      }
      
      // Sprawdzaj custom permissions
      if (!user.permissions.includes(requiredPermission)) {
        return res.status(403).json({
          status: 'error',
          message: 'Permission denied'
        });
      }
      
      next();
    } catch (err) {
      res.status(500).json({ error: err.message });
    }
  };
};

module.exports = {
  // ...
  checkUserPermission
};
```

### Krok 8: Admin Panel Routes

**Plik: `routes/admin.js`**

```javascript
const express = require('express');
const { protect } = require('../middleware/auth');
const { adminOnly } = require('../middleware/authorize');
const { ROLES } = require('../config/permissions');

const router = express.Router();

// Admin routes
router.use(protect, adminOnly);  // Wszystkie admin routes wymagają admin roli

// Assign role
router.post('/users/:id/assign-role', async (req, res) => {
  const { role } = req.body;
  
  if (!Object.values(ROLES).includes(role)) {
    return res.status(400).json({ error: 'Invalid role' });
  }
  
  const user = await User.findByIdAndUpdate(req.params.id, { role }, { new: true });
  res.json({ status: 'success', data: user });
});

// Give permission
router.post('/users/:id/permissions', async (req, res) => {
  const { permissions } = req.body;
  
  const user = await User.findByIdAndUpdate(
    req.params.id,
    { permissions },
    { new: true }
  );
  
  res.json({ status: 'success', data: user });
});

// Get activity log
router.get('/logs', async (req, res) => {
  const logs = await AuditLog.find().sort({ createdAt: -1 });
  res.json(logs);
});

module.exports = router;
```

### Krok 9: Audit Logging

**Plik: `middleware/auditLog.js`**

```javascript
const AuditLog = require('../models/AuditLog');

const logAction = async (req, res, next) => {
  // Zaloguj akcję przed
  const originalSend = res.send;
  
  res.send = function(data) {
    // Po zakończeniu, zapisz log
    if (req.user && req.method !== 'GET') {
      AuditLog.create({
        userId: req.user.userId,
        action: `${req.method} ${req.path}`,
        status: res.statusCode,
        timestamp: new Date()
      });
    }
    
    res.send = originalSend;
    return res.send(data);
  };
  
  next();
};

module.exports = { logAction };
```

## 6. TESTOWANIE

**Admin:**

```
POST /api/admin/users/:id/assign-role
{
  "role": "moderator"
}
```

**Moderator:**

```
DELETE /api/posts/123
(Allowed - moderator role)
```

**User:**

```
DELETE /api/posts/123
(403 - Access denied)
```

## 7. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Role-based access control  
✅ Permissions system  
✅ Authorization middleware  
✅ Dynamic permissions  
✅ Audit logging  

## 8. NASTĘPNA LEKCJA

**Lekcja 11.4: Sesja praktyczna**
- Pełny auth system
- JWT + RBAC
- Best practices

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7