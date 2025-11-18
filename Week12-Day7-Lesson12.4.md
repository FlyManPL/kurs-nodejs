# TYDZIEŃ 12 - DZIEŃ 7: Sesja praktyczna - Production-Ready API

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Budować production-ready API
- Tworzyć integration testy
- Zarządzać błędami i logami
- Wdrażać na produkcję
- Monitorować aplikację

## 2. CZAS POTRZEBNY

**90 minut** (70 min kodowanie + 20 min deployment/testing)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Express + Mongoose ✅
- Testing (Mocha + Chai) ✅
- Logging (Winston + Morgan) ✅
- Postman + Thunder Client ✅

## 4. PROJEKT: Complete Blog API

Pełny API z:
- Environment configuration
- Unit + Integration tests
- Error handling + Logging
- Production deployment ready
- Full CRUD + Auth

## 5. STRUKTURA PROJEKTU

```
blog-api/
├── src/
│   ├── models/
│   │   ├── User.js
│   │   ├── Post.js
│   │   └── Comment.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── postController.js
│   │   └── commentController.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── posts.js
│   │   └── comments.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── errorHandler.js
│   │   └── morgan.js
│   ├── utils/
│   │   ├── errors.js
│   │   ├── logger.js
│   │   └── jwt.js
│   ├── config/
│   │   └── env.js
│   └── app.js
├── test/
│   ├── unit/
│   │   ├── models/
│   │   └── utils/
│   └── integration/
│       ├── auth.test.js
│       ├── posts.test.js
│       └── comments.test.js
├── logs/
│   ├── error.log
│   └── all.log
├── .env
├── .env.example
├── .env.test
├── .gitignore
├── package.json
└── server.js
```

## 6. KEY FILES

### Krok 1: .env Setup

```env
# Development
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/blog_dev
MONGODB_TEST_URI=mongodb://localhost:27017/blog_test
JWT_SECRET=dev-secret-key-123456789012345678901234
LOG_LEVEL=debug
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
```

### Krok 2: Config

```javascript
// config/env.js
require('dotenv').config();

const requiredVars = [
  'PORT',
  'NODE_ENV',
  'MONGODB_URI',
  'JWT_SECRET'
];

requiredVars.forEach(v => {
  if (!process.env[v]) throw new Error(`Missing: ${v}`);
});

module.exports = {
  port: process.env.PORT || 3000,
  nodeEnv: process.env.NODE_ENV || 'development',
  mongodbUri: process.env.MONGODB_URI,
  mongodbTestUri: process.env.MONGODB_TEST_URI,
  jwt: {
    secret: process.env.JWT_SECRET,
    expiresIn: '15m'
  },
  logging: {
    level: process.env.LOG_LEVEL || 'info'
  },
  cors: {
    origins: (process.env.ALLOWED_ORIGINS || 'localhost:3000').split(',')
  }
};
```

### Krok 3: Complete App

```javascript
// app.js
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const config = require('./config/env');
const morganMiddleware = require('./middleware/morgan');
const errorHandler = require('./middleware/errorHandler');
const logger = require('./utils/logger');

const app = express();

// Middleware
app.use(express.json());
app.use(cors({ origin: config.cors.origins }));
app.use(morganMiddleware);

// DB
mongoose.connect(config.mongodbUri)
  .then(() => logger.info('✅ MongoDB connected'))
  .catch(err => logger.error(`❌ DB Error: ${err.message}`));

// Routes
app.use('/api/auth', require('./routes/auth'));
app.use('/api/posts', require('./routes/posts'));
app.use('/api/comments', require('./routes/comments'));

// 404
app.use((req, res) => {
  logger.warn(`404: ${req.method} ${req.path}`);
  res.status(404).json({ error: 'Not found' });
});

// Error Handler (LAST!)
app.use(errorHandler);

module.exports = app;
```

### Krok 4: Server

```javascript
// server.js
const app = require('./src/app');
const config = require('./src/config/env');
const logger = require('./src/utils/logger');

const server = app.listen(config.port, () => {
  logger.info(`
╔════════════════════════════════╗
║  🚀 Server Started             ║
╠════════════════════════════════╣
║  📍 Port: ${config.port}
║  🌍 Env: ${config.nodeEnv}
║  📊 Log level: ${config.logging.level}
╚════════════════════════════════╝
  `);
});

// Graceful shutdown
process.on('SIGTERM', () => {
  logger.info('SIGTERM received, shutting down gracefully');
  server.close(() => {
    logger.info('Server closed');
    process.exit(0);
  });
});
```

### Krok 5: Integration Tests

```javascript
// test/integration/posts.test.js
const { expect } = require('chai');
const mongoose = require('mongoose');
const request = require('supertest');
const app = require('../../src/app');
const Post = require('../../src/models/Post');
const User = require('../../src/models/User');

describe('POST API Integration', () => {
  before(async () => {
    await mongoose.connect(process.env.MONGODB_TEST_URI);
  });

  afterEach(async () => {
    await Post.deleteMany({});
    await User.deleteMany({});
  });

  after(async () => {
    await mongoose.disconnect();
  });

  describe('POST /api/posts', () => {
    it('should create post', async () => {
      const user = await User.create({
        name: 'Test',
        email: 'test@example.com',
        password: 'pass123'
      });

      const res = await request(app)
        .post('/api/posts')
        .set('Authorization', `Bearer ${token}`)
        .send({
          title: 'Test Post',
          content: 'Test content'
        });

      expect(res.status).to.equal(201);
      expect(res.body).to.have.property('_id');
      expect(res.body.title).to.equal('Test Post');
    });

    it('should return 400 without title', async () => {
      const res = await request(app)
        .post('/api/posts')
        .send({ content: 'No title' });

      expect(res.status).to.equal(400);
      expect(res.body.status).to.equal('error');
    });
  });

  describe('GET /api/posts', () => {
    it('should get all posts', async () => {
      await Post.create({
        title: 'Post 1',
        content: 'Content 1',
        author: userId
      });

      const res = await request(app)
        .get('/api/posts');

      expect(res.status).to.equal(200);
      expect(res.body).to.be.an('array');
    });
  });
});
```

### Krok 6: Package.json Scripts

```json
{
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "NODE_ENV=test mocha 'test/**/*.test.js'",
    "test:watch": "NODE_ENV=test mocha --watch 'test/**/*.test.js'",
    "test:unit": "NODE_ENV=test mocha 'test/unit/**/*.test.js'",
    "test:integration": "NODE_ENV=test mocha 'test/integration/**/*.test.js'",
    "lint": "eslint src",
    "format": "prettier --write 'src/**/*.js'"
  }
}
```

## 7. DEPLOYMENT CHECKLIST

```
✅ Environment variables (.env setup)
✅ Error handling (Custom errors + middleware)
✅ Logging (Winston + Morgan)
✅ Unit tests (Models + Utils)
✅ Integration tests (API endpoints)
✅ Security (JWT + RBAC)
✅ CORS configuration
✅ Database indexing
✅ Graceful shutdown
✅ Health check endpoint
✅ Documentation (README + Swagger)
```

## 8. PRODUCTION DEPLOYMENT

### Docker

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY src ./src

EXPOSE 3000

CMD ["node", "src/server.js"]
```

### docker-compose.yml

```yaml
version: '3.9'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - MONGODB_URI=mongodb://mongo:27017/blog
    depends_on:
      - mongo

  mongo:
    image: mongo:latest
    volumes:
      - mongo-data:/data/db
    ports:
      - "27017:27017"

volumes:
  mongo-data:
```

## 9. PODSUMOWANIE TYGODNIA 12

Co nauczyłeś się w TYGODNIU 12:

**Lekcja 12.1:**
✅ Environment variables (.env)  
✅ Configuration management  
✅ Multiple environments  

**Lekcja 12.2:**
✅ Unit testing (Mocha + Chai)  
✅ Test structure  
✅ Assertions  

**Lekcja 12.3:**
✅ Error handling (custom errors)  
✅ Global error middleware  
✅ Logging (Winston + Morgan)  

**Lekcja 12.4 (dzisiaj):**
✅ Integration testing  
✅ Production setup  
✅ Deployment ready  

---

**Godzina**: 90 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 12 - TESTING & LOGGING OPANOWANY!

---

**Gratulacje! API jest production-ready!** 🚀