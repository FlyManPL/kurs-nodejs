# TYDZIEŃ 7 - DZIEŃ 7: Sesja praktyczna - Express API

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Budować pełne CRUD API
- Implementować proper error handling
- Standaryzować responses
- Testować API w Postmanie
- Deployować aplikację

## 2. CZAS POTRZEBNY

**60 minut** (55 min kodowanie + 5 min testowanie)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Postman (testowanie) ✅
- Git (opcjonalnie) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Professional API Structure

```
project/
├── app.js                  (Main app)
├── routes/
│   ├── users.js
│   ├── posts.js
│   └── index.js
├── controllers/
│   ├── userController.js
│   └── postController.js
├── middleware/
│   ├── errorHandler.js
│   └── logger.js
├── models/
│   ├── User.js
│   └── Post.js
├── package.json
└── .env
```

### 4.2 API Response Standard

```json
{
  "status": "success" | "error",
  "data": {},
  "message": "Optional message",
  "timestamp": "2025-11-17T..."
}
```

## 5. KROK PO KROKU

### Projekt: Blog API

**Cel:** Pełne API dla bloga (posts + comments)

### Krok 1: Setup

```bash
mkdir express-blog-api
cd express-blog-api

npm init -y
npm install express cors dotenv
npm install -D nodemon

# Struktura
mkdir routes controllers middleware models utils

# Files
touch app.js .env

code .
```

### Krok 2: package.json

```json
{
  "name": "express-blog-api",
  "version": "1.0.0",
  "description": "Blog API with Express",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "echo \"Tests running...\""
  },
  "keywords": ["blog", "api", "express"],
  "author": "Your Name",
  "license": "MIT",
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.0.0",
    "express": "^4.18.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

### Krok 3: Environment

**Plik: `.env`**

```
PORT=3000
NODE_ENV=development
API_VERSION=1.0.0
```

### Krok 4: Response Utilities

**Plik: `utils/response.js`**

```javascript
// Standardized response format
class Response {
  static success(res, data, message = 'Success', statusCode = 200) {
    return res.status(statusCode).json({
      status: 'success',
      message,
      data,
      timestamp: new Date().toISOString()
    });
  }

  static error(res, message = 'Error', statusCode = 400, errors = null) {
    return res.status(statusCode).json({
      status: 'error',
      message,
      errors,
      timestamp: new Date().toISOString()
    });
  }

  static created(res, data, message = 'Created successfully') {
    return this.success(res, data, message, 201);
  }

  static notFound(res, message = 'Resource not found') {
    return this.error(res, message, 404);
  }

  static unauthorized(res, message = 'Unauthorized') {
    return this.error(res, message, 401);
  }

  static forbidden(res, message = 'Forbidden') {
    return this.error(res, message, 403);
  }

  static badRequest(res, message = 'Bad request', errors = null) {
    return this.error(res, message, 400, errors);
  }

  static serverError(res, message = 'Internal server error') {
    return this.error(res, message, 500);
  }
}

module.exports = Response;
```

### Krok 5: Models

**Plik: `models/Post.js`**

```javascript
class Post {
  static #posts = [
    {
      id: 1,
      title: 'Nauka Express.js',
      content: 'Express to minimalny framework...',
      author: 'John',
      createdAt: new Date('2025-01-01'),
      comments: [1, 2]
    },
    {
      id: 2,
      title: 'Node.js Best Practices',
      content: 'Przy tworzeniu aplikacji należy...',
      author: 'Jane',
      createdAt: new Date('2025-01-05'),
      comments: [3]
    }
  ];

  static #nextId = 3;

  static getAll() {
    return this.#posts;
  }

  static getById(id) {
    return this.#posts.find(p => p.id === id);
  }

  static create(data) {
    const post = {
      id: this.#nextId++,
      ...data,
      createdAt: new Date(),
      comments: []
    };
    this.#posts.push(post);
    return post;
  }

  static update(id, data) {
    const post = this.getById(id);
    if (!post) return null;

    Object.assign(post, data, { createdAt: post.createdAt });
    return post;
  }

  static delete(id) {
    const index = this.#posts.findIndex(p => p.id === id);
    if (index === -1) return null;

    const deleted = this.#posts.splice(index, 1)[0];
    return deleted;
  }

  static search(query) {
    return this.#posts.filter(p =>
      p.title.toLowerCase().includes(query.toLowerCase()) ||
      p.content.toLowerCase().includes(query.toLowerCase())
    );
  }
}

module.exports = Post;
```

### Krok 6: Controllers

**Plik: `controllers/postController.js`**

```javascript
const Post = require('../models/Post');
const Response = require('../utils/response');

class PostController {
  // GET all posts
  static getAll(req, res) {
    try {
      const { search, sort } = req.query;
      let posts = Post.getAll();

      // Search
      if (search) {
        posts = Post.search(search);
      }

      // Sort
      if (sort === 'newest') {
        posts.sort((a, b) => b.createdAt - a.createdAt);
      } else if (sort === 'oldest') {
        posts.sort((a, b) => a.createdAt - b.createdAt);
      }

      return Response.success(res, posts, `Found ${posts.length} posts`);
    } catch (error) {
      return Response.serverError(res, error.message);
    }
  }

  // GET single post
  static getById(req, res) {
    try {
      const post = Post.getById(parseInt(req.params.id));

      if (!post) {
        return Response.notFound(res, 'Post not found');
      }

      return Response.success(res, post);
    } catch (error) {
      return Response.serverError(res, error.message);
    }
  }

  // POST create
  static create(req, res) {
    try {
      const { title, content, author } = req.body;

      // Validation
      const errors = {};
      if (!title) errors.title = 'Title is required';
      if (!content) errors.content = 'Content is required';
      if (!author) errors.author = 'Author is required';

      if (Object.keys(errors).length > 0) {
        return Response.badRequest(res, 'Validation failed', errors);
      }

      const post = Post.create({ title, content, author });
      return Response.created(res, post, 'Post created');
    } catch (error) {
      return Response.serverError(res, error.message);
    }
  }

  // PUT update
  static update(req, res) {
    try {
      const post = Post.getById(parseInt(req.params.id));

      if (!post) {
        return Response.notFound(res, 'Post not found');
      }

      const { title, content, author } = req.body;

      const updated = Post.update(post.id, {
        ...(title && { title }),
        ...(content && { content }),
        ...(author && { author })
      });

      return Response.success(res, updated, 'Post updated');
    } catch (error) {
      return Response.serverError(res, error.message);
    }
  }

  // DELETE
  static delete(req, res) {
    try {
      const post = Post.getById(parseInt(req.params.id));

      if (!post) {
        return Response.notFound(res, 'Post not found');
      }

      Post.delete(post.id);
      return Response.success(res, null, 'Post deleted');
    } catch (error) {
      return Response.serverError(res, error.message);
    }
  }

  // GET statistics
  static getStats(req, res) {
    try {
      const posts = Post.getAll();
      const stats = {
        total: posts.length,
        byAuthor: {},
        averageComments: 0
      };

      posts.forEach(p => {
        stats.byAuthor[p.author] = (stats.byAuthor[p.author] || 0) + 1;
      });

      if (posts.length > 0) {
        const totalComments = posts.reduce((sum, p) => sum + p.comments.length, 0);
        stats.averageComments = (totalComments / posts.length).toFixed(2);
      }

      return Response.success(res, stats);
    } catch (error) {
      return Response.serverError(res, error.message);
    }
  }
}

module.exports = PostController;
```

### Krok 7: Routes

**Plik: `routes/posts.js`**

```javascript
const express = require('express');
const PostController = require('../controllers/postController');

const router = express.Router();

// GET /api/posts - All posts
router.get('/', PostController.getAll);

// GET /api/posts/stats - Statistics
router.get('/stats', PostController.getStats);

// GET /api/posts/:id - Single post
router.get('/:id', PostController.getById);

// POST /api/posts - Create
router.post('/', PostController.create);

// PUT /api/posts/:id - Update
router.put('/:id', PostController.update);

// DELETE /api/posts/:id - Delete
router.delete('/:id', PostController.delete);

module.exports = router;
```

### Krok 8: Middleware

**Plik: `middleware/errorHandler.js`**

```javascript
const Response = require('../utils/response');

// 404 handler
const notFoundHandler = (req, res) => {
  return Response.notFound(res, `Route ${req.originalUrl} not found`);
};

// Error handler
const errorHandler = (err, req, res, next) => {
  console.error('❌ Error:', err.message);

  if (res.headersSent) {
    return next(err);
  }

  return Response.serverError(res, err.message);
};

// Logger middleware
const logger = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(
      `${new Date().toISOString()} - ${req.method} ${req.originalUrl} - ${res.statusCode} (${duration}ms)`
    );
  });

  next();
};

module.exports = {
  notFoundHandler,
  errorHandler,
  logger
};
```

### Krok 9: Main Application

**Plik: `app.js`**

```javascript
require('dotenv').config();

const express = require('express');
const cors = require('cors');
const {
  notFoundHandler,
  errorHandler,
  logger
} = require('./middleware/errorHandler');
const postRoutes = require('./routes/posts');

const app = express();
const PORT = process.env.PORT || 3000;

// ========================================
// MIDDLEWARE
// ========================================

app.use(cors());
app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(logger);

// ========================================
// ROUTES
// ========================================

// Health check
app.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    uptime: process.uptime(),
    environment: process.env.NODE_ENV
  });
});

// API routes
app.use('/api/posts', postRoutes);

// ========================================
// ERROR HANDLERS (LAST!)
// ========================================

app.use(notFoundHandler);
app.use(errorHandler);

// ========================================
// SERVER
// ========================================

app.listen(PORT, () => {
  console.log(`
╔═══════════════════════════════════════╗
║       🚀 Express Blog API              ║
╠═══════════════════════════════════════╣
║ 📍 http://localhost:${PORT}
║ 🌍 Environment: ${process.env.NODE_ENV}
║ 📦 Version: ${process.env.API_VERSION}
╚═══════════════════════════════════════╝

📚 Available Endpoints:
  GET    /health
  GET    /api/posts
  GET    /api/posts/:id
  GET    /api/posts/stats
  POST   /api/posts
  PUT    /api/posts/:id
  DELETE /api/posts/:id

Test with Postman or curl!
  `);
});

module.exports = app;
```

### Krok 10: Uruchomienie

```bash
npm run dev

# Output:
# ╔═══════════════════════════════════════╗
# ║       🚀 Express Blog API              ║
# ╠═══════════════════════════════════════╣
# ║ 📍 http://localhost:3000
# ║ 🌍 Environment: development
# ║ 📦 Version: 1.0.0
# ╚═══════════════════════════════════════╝
```

## 6. TESTOWANIE W POSTMANIE

### GET all posts
```
GET http://localhost:3000/api/posts
```

### GET with search
```
GET http://localhost:3000/api/posts?search=Express&sort=newest
```

### GET one
```
GET http://localhost:3000/api/posts/1
```

### POST create
```
POST http://localhost:3000/api/posts
Content-Type: application/json

{
  "title": "Nowy post",
  "content": "Zawartość posta...",
  "author": "Ty"
}
```

### PUT update
```
PUT http://localhost:3000/api/posts/1
Content-Type: application/json

{
  "title": "Zaktualizowany tytuł"
}
```

### DELETE
```
DELETE http://localhost:3000/api/posts/1
```

### GET stats
```
GET http://localhost:3000/api/posts/stats
```

## 7. POSTMAN COLLECTION

Zapisz jako `blog-api.postman_collection.json`:

```json
{
  "info": {
    "name": "Blog API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Get All Posts",
      "request": {
        "method": "GET",
        "url": "http://localhost:3000/api/posts"
      }
    },
    {
      "name": "Create Post",
      "request": {
        "method": "POST",
        "url": "http://localhost:3000/api/posts",
        "body": {
          "mode": "raw",
          "raw": "{\"title\": \"New\", \"content\": \"...\", \"author\": \"John\"}"
        }
      }
    }
  ]
}
```

## 8. CZĘSTE BŁĘDY

### Błąd 1: Middleware order

```javascript
// ❌ BŁĄD
app.use(notFoundHandler);
app.use('/api', routes);  // Nigdy nie zadziała!

// ✅ DOBRZE
app.use('/api', routes);
app.use(notFoundHandler);  // Ostatni!
```

### Błąd 2: Brak validation

```javascript
// ❌ BŁĄD - Czy tytuł jest valid?
Post.create(req.body);

// ✅ DOBRZE
if (!title) {
  return Response.badRequest(res, 'Title required');
}
```

## 9. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 7:

**Lekcja 7.1:**
✅ Express basics
✅ HTTP methods

**Lekcja 7.2:**
✅ Routing i parametry
✅ Path i query

**Lekcja 7.3:**
✅ Response handling
✅ Status codes

**Lekcja 7.4 (dzisiaj):**
✅ Pełny CRUD API
✅ Professional structure
✅ Error handling
✅ Testing

## 10. NASTĘPNA LEKCJA

**TYDZIEŃ 8: Middleware i modularna struktura**

Lekcja 8.1: Middleware zaawansowany
- Custom middleware
- Authentication
- Logging

---

**Godzina**: 60 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 7 - EXPRESS BASICS OPANOWANY!

---

**Gratulacje! Opanowałeś Express.js!** 🎉