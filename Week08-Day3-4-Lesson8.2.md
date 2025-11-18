# TYDZIEŃ 8 - DZIEŃ 3-4: Router i modularna struktura

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Używać `express.Router()`
- Montować routery w aplikacji
- Separować logikę na moduły
- Tworzyć namespace routes
- Budować skalowaną architekturę

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Express (z lekcji 8.1) ✅
- Postman ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 express.Router()

```javascript
// Router to mini-aplikacja
const router = express.Router();

router.get('/', (req, res) => {
  res.json({ message: 'Users list' });
});

router.post('/', (req, res) => {
  res.json({ message: 'User created' });
});

// Montuj router
app.use('/api/users', router);

// Routes będą:
// GET /api/users
// POST /api/users
```

### 4.2 Struktura Modularna

```
project/
├── app.js                 (main)
├── routes/
│   ├── users.js           (users router)
│   ├── posts.js           (posts router)
│   └── index.js           (combine routers)
├── controllers/
│   ├── userController.js
│   └── postController.js
└── middleware/
    └── auth.js
```

### 4.3 MVC Pattern

```
Model  → Baza danych (User.js)
View   → Response (res.json)
Controller → Logika biznesowa (userController.js)
Router → Routing (users.js)
```

## 5. KROK PO KROKU

### Krok 1: Prosty Router

**Plik: `app.js`**

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.use(express.json());

// ========================================
// ROUTER
// ========================================

// Stwórz router
const userRouter = express.Router();

// Definuj routes na routerze
userRouter.get('/', (req, res) => {
  res.json({ message: 'Get all users' });
});

userRouter.get('/:id', (req, res) => {
  res.json({ message: `Get user ${req.params.id}` });
});

userRouter.post('/', (req, res) => {
  res.json({ message: 'User created' });
});

// Montuj router na ścieżkę
app.use('/api/users', userRouter);

// ========================================
// REQUESTS
// ========================================
// GET /api/users → Get all users
// GET /api/users/5 → Get user 5
// POST /api/users → User created

app.listen(PORT, () => {
  console.log(`🚀 http://localhost:${PORT}`);
});
```

### Krok 2: Wiele Routerów

**Plik: `app.js`** - Rozszerz:

```javascript
// ========================================
// POSTS ROUTER
// ========================================

const postRouter = express.Router();

postRouter.get('/', (req, res) => {
  res.json({ message: 'Get all posts' });
});

postRouter.post('/', (req, res) => {
  res.json({ message: 'Post created' });
});

// Montuj drugi router
app.use('/api/posts', postRouter);

// ========================================
// COMMENTS ROUTER
// ========================================

const commentRouter = express.Router();

commentRouter.get('/', (req, res) => {
  res.json({ message: 'Get all comments' });
});

// Montuj trzeci router
app.use('/api/comments', commentRouter);

// ========================================
// REQUESTS
// ========================================
// GET /api/users → Users
// GET /api/posts → Posts
// GET /api/comments → Comments
```

### Krok 3: Middleware w Routerze

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// ROUTER-LEVEL MIDDLEWARE
// ========================================

// Middleware tylko dla /api/admin
const adminRouter = express.Router();

// Middleware do sprawdzenia roli
adminRouter.use((req, res, next) => {
  console.log('🔐 Admin authorization check');
  req.user = { role: 'admin' };
  next();
});

adminRouter.get('/dashboard', (req, res) => {
  res.json({
    message: 'Admin dashboard',
    user: req.user
  });
});

adminRouter.get('/settings', (req, res) => {
  res.json({ message: 'Admin settings' });
});

app.use('/admin', adminRouter);

// GET /admin/dashboard → przejdzie przez middleware
```

### Krok 4: Separacja na Pliki

**Plik: `routes/users.js`**

```javascript
const express = require('express');
const router = express.Router();

// Symuluj bazę danych
const users = [
  { id: 1, name: 'John', email: 'john@example.com' },
  { id: 2, name: 'Jane', email: 'jane@example.com' }
];

// GET all users
router.get('/', (req, res) => {
  res.json({
    status: 'success',
    data: users
  });
});

// GET single user
router.get('/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  
  if (!user) {
    return res.status(404).json({
      status: 'error',
      message: 'User not found'
    });
  }
  
  res.json({
    status: 'success',
    data: user
  });
});

// POST create user
router.post('/', (req, res) => {
  const { name, email } = req.body;
  
  if (!name || !email) {
    return res.status(400).json({
      status: 'error',
      message: 'Name and email required'
    });
  }
  
  const newUser = {
    id: users.length + 1,
    name,
    email
  };
  
  users.push(newUser);
  
  res.status(201).json({
    status: 'success',
    data: newUser
  });
});

// PUT update user
router.put('/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  
  if (!user) {
    return res.status(404).json({
      status: 'error',
      message: 'User not found'
    });
  }
  
  if (req.body.name) user.name = req.body.name;
  if (req.body.email) user.email = req.body.email;
  
  res.json({
    status: 'success',
    data: user
  });
});

// DELETE user
router.delete('/:id', (req, res) => {
  const index = users.findIndex(u => u.id === parseInt(req.params.id));
  
  if (index === -1) {
    return res.status(404).json({
      status: 'error',
      message: 'User not found'
    });
  }
  
  const deleted = users.splice(index, 1)[0];
  
  res.json({
    status: 'success',
    message: 'User deleted',
    data: deleted
  });
});

module.exports = router;
```

### Krok 5: Drugi Router - Posts

**Plik: `routes/posts.js`**

```javascript
const express = require('express');
const router = express.Router();

const posts = [
  { id: 1, title: 'Learn Express', content: 'Express is great', userId: 1 },
  { id: 2, title: 'Node.js Tips', content: '10 tips...', userId: 2 }
];

router.get('/', (req, res) => {
  res.json({
    status: 'success',
    data: posts
  });
});

router.get('/:id', (req, res) => {
  const post = posts.find(p => p.id === parseInt(req.params.id));
  
  if (!post) {
    return res.status(404).json({
      status: 'error',
      message: 'Post not found'
    });
  }
  
  res.json({
    status: 'success',
    data: post
  });
});

router.post('/', (req, res) => {
  const { title, content, userId } = req.body;
  
  if (!title || !content) {
    return res.status(400).json({
      status: 'error',
      message: 'Title and content required'
    });
  }
  
  const newPost = {
    id: posts.length + 1,
    title,
    content,
    userId: userId || 1
  };
  
  posts.push(newPost);
  
  res.status(201).json({
    status: 'success',
    data: newPost
  });
});

module.exports = router;
```

### Krok 6: Main App

**Plik: `app.js`** - Simplified

```javascript
const express = require('express');
const userRouter = require('./routes/users');
const postRouter = require('./routes/posts');

const app = express();
const PORT = 3000;

app.use(express.json());

// ========================================
// MIDDLEWARE
// ========================================

app.use((req, res, next) => {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.path}`);
  next();
});

// ========================================
// ROUTES
// ========================================

app.use('/api/users', userRouter);
app.use('/api/posts', postRouter);

// ========================================
// ERROR HANDLERS
// ========================================

app.use((req, res) => {
  res.status(404).json({
    status: 'error',
    message: 'Route not found'
  });
});

app.use((err, req, res, next) => {
  console.error(err.message);
  res.status(500).json({
    status: 'error',
    message: 'Internal server error'
  });
});

app.listen(PORT, () => {
  console.log(`🚀 http://localhost:${PORT}`);
});
```

### Krok 7: Controllers - Separacja Logiki

**Plik: `controllers/userController.js`**

```javascript
// Symuluj bazę
const users = [
  { id: 1, name: 'John' },
  { id: 2, name: 'Jane' }
];

class UserController {
  // GET all
  static getAll(req, res) {
    res.json({
      status: 'success',
      data: users
    });
  }

  // GET by id
  static getById(req, res) {
    const user = users.find(u => u.id === parseInt(req.params.id));
    
    if (!user) {
      return res.status(404).json({
        status: 'error',
        message: 'User not found'
      });
    }
    
    res.json({
      status: 'success',
      data: user
    });
  }

  // POST create
  static create(req, res) {
    const { name } = req.body;
    
    if (!name) {
      return res.status(400).json({
        status: 'error',
        message: 'Name required'
      });
    }
    
    const newUser = {
      id: users.length + 1,
      name
    };
    
    users.push(newUser);
    
    res.status(201).json({
      status: 'success',
      data: newUser
    });
  }

  // PUT update
  static update(req, res) {
    const user = users.find(u => u.id === parseInt(req.params.id));
    
    if (!user) {
      return res.status(404).json({
        status: 'error',
        message: 'User not found'
      });
    }
    
    if (req.body.name) user.name = req.body.name;
    
    res.json({
      status: 'success',
      data: user
    });
  }

  // DELETE
  static delete(req, res) {
    const index = users.findIndex(u => u.id === parseInt(req.params.id));
    
    if (index === -1) {
      return res.status(404).json({
        status: 'error',
        message: 'User not found'
      });
    }
    
    const deleted = users.splice(index, 1)[0];
    
    res.json({
      status: 'success',
      data: deleted
    });
  }
}

module.exports = UserController;
```

### Krok 8: Router z Controllerem

**Plik: `routes/users.js`** - Refactored

```javascript
const express = require('express');
const UserController = require('../controllers/userController');

const router = express.Router();

router.get('/', UserController.getAll);
router.get('/:id', UserController.getById);
router.post('/', UserController.create);
router.put('/:id', UserController.update);
router.delete('/:id', UserController.delete);

module.exports = router;
```

### Krok 9: Middleware dla Routera

**Plik: `routes/users.js`** - Dodaj middleware

```javascript
const express = require('express');
const UserController = require('../controllers/userController');

const router = express.Router();

// Middleware tylko dla tego routera
router.use((req, res, next) => {
  console.log('🔍 User router middleware');
  next();
});

// POST i PUT wymagają autoryzacji
const authenticate = (req, res, next) => {
  console.log('🔐 Checking authentication');
  next();
};

router.get('/', UserController.getAll);
router.get('/:id', UserController.getById);
router.post('/', authenticate, UserController.create);
router.put('/:id', authenticate, UserController.update);
router.delete('/:id', authenticate, UserController.delete);

module.exports = router;
```

### Krok 10: Nested Routes

**Plik: `routes/index.js`** - Combine routers

```javascript
const express = require('express');
const userRouter = require('./users');
const postRouter = require('./posts');

const router = express.Router();

// Namespace all routes
router.use('/users', userRouter);
router.use('/posts', postRouter);

// Version routes
// /api/v1/users
// /api/v1/posts

module.exports = router;
```

**Plik: `app.js`** - Use combined router

```javascript
const express = require('express');
const apiRouter = require('./routes');

const app = express();

app.use(express.json());
app.use('/api/v1', apiRouter);

app.listen(3000);
```

## 6. KOD DO SKOPIOWANIA

### Struktura Projektowa

```
project/
├── app.js
├── package.json
├── routes/
│   ├── index.js
│   ├── users.js
│   └── posts.js
└── controllers/
    ├── userController.js
    └── postController.js
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Wiele Routerów

Stwórz co najmniej 3 routery dla różnych zasobów (users, posts, comments)

### Ćwiczenie 2: Controllers

Przenieś logikę z routes do controllers

### Ćwiczenie 3: Middleware w Routerze

Dodaj middleware które:
- Loguje żądania
- Sprawdza autentykację
- Waliduje dane

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie module.exports

```javascript
// ❌ BŁĄD
const router = express.Router();
router.get('/', ...);
// Zapomniał exportu!

// ✅ DOBRZE
const router = express.Router();
router.get('/', ...);
module.exports = router;
```

### Błąd 2: app.use() vs router.use()

```javascript
// ❌ BŁĄD
const router = require('./routes/users');
app.use(router);  // Montuje na /

// ✅ DOBRZE
app.use('/api/users', router);  // Montuje na /api/users
```

### Błąd 3: Middleware ordem w routerze

```javascript
// ❌ BŁĄD
router.post('/', controller);
router.use(authenticate);  // Za late!

// ✅ DOBRZE
router.use(authenticate);
router.post('/', controller);
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ express.Router() - mini-aplikacje  
✅ Montowanie routerów  
✅ Separacja na moduły  
✅ MVC pattern (Model, View, Controller)  
✅ Controllers do logiki biznesowej  
✅ Middleware w routerach  
✅ Skalowana architektura  

## 10. NASTĘPNA LEKCJA

**Lekcja 8.3: Obsługa błędów i pliki statyczne**
- Static files: `express.static()`
- Error handling middleware
- 404 handler

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6