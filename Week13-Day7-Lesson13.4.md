# TYDZIEŃ 13 - DZIEŃ 7: Sesja praktyczna - Production-Grade API

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Budować production-ready API
- Integrować validację + pagination + rate limiting
- Implementować security best practices
- Deployować na produkcję
- Dokumentować API

## 2. CZAS POTRZEBNY

**90 minut** (70 min kodowanie + 20 min testing)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Express + Mongoose ✅
- Joi + express-rate-limit ✅
- Postman + Docker ✅

## 4. PROJEKT: Advanced Blog API

Pełny production API z:
- Advanced validation (Joi)
- Pagination + filtering + sorting
- Rate limiting
- Security headers
- Documentation
- Docker deployment

## 5. STRUKTURA

```
blog-api/
├── src/
│   ├── models/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── schemas/
│   ├── utils/
│   ├── app.js
│   └── server.js
├── test/
├── docs/
├── Dockerfile
├── docker-compose.yml
└── .env
```

## 6. IMPLEMENTACJA

### Models (with validation hooks)

```javascript
// models/Post.js
const postSchema = new Schema({
  title: { type: String, required: true, index: true },
  content: { type: String, required: true, text: true },
  author: { type: ObjectId, ref: 'User', required: true, index: true },
  status: { type: String, enum: ['draft', 'published'], default: 'draft', index: true },
  tags: [String],
  createdAt: { type: Date, default: Date.now, index: true }
});

postSchema.index({ status: 1, createdAt: -1 });
```

### Controllers (with QueryBuilder)

```javascript
// controllers/postController.js
exports.getAllPosts = async (req, res, next) => {
  try {
    const qb = new QueryBuilder(Post.find(), req.query);
    qb.setFilter().setSort().setPagination();
    
    const total = await qb.getTotal();
    const posts = await qb.apply().lean();
    
    res.json({
      status: 'success',
      meta: qb.buildMeta(total),
      data: posts
    });
  } catch (err) {
    next(err);
  }
};
```

### Routes (with all middleware)

```javascript
// routes/posts.js
const router = express.Router();

router.get('/',
  generalLimiter,
  validateQuery(querySchema),
  postController.getAllPosts
);

router.post('/',
  protect,
  createLimiter,
  validate(postCreateSchema),
  postController.createPost
);

router.put('/:id',
  protect,
  validate(postUpdateSchema),
  postController.updatePost
);

router.delete('/:id',
  protect,
  adminOnly,
  postController.deletePost
);

module.exports = router;
```

### App.js (Production Ready)

```javascript
// app.js
const express = require('express');
const mongoose = require('mongoose');
const helmet = require('helmet');
const mongoSanitize = require('express-mongo-sanitize');
const morganMiddleware = require('./middleware/morgan');
const { generalLimiter } = require('./middleware/rateLimiter');
const errorHandler = require('./middleware/errorHandler');

const app = express();

// Security middleware
app.use(helmet());
app.use(mongoSanitize());
app.use(express.json({ limit: '10kb' }));
app.use(morganMiddleware);

// Rate limiting
app.use('/api/', generalLimiter);

// DB connection
mongoose.connect(process.env.MONGODB_URI);

// Routes
app.use('/api/posts', require('./routes/posts'));
app.use('/api/users', require('./routes/users'));
app.use('/api/auth', require('./routes/auth'));

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'ok', timestamp: new Date() });
});

// 404 + Error handlers (LAST!)
app.use((req, res) => res.status(404).json({ error: 'Not found' }));
app.use(errorHandler);

module.exports = app;
```

### API Documentation

```javascript
/**
 * @swagger
 * /api/posts:
 *   get:
 *     summary: Get all posts
 *     parameters:
 *       - in: query
 *         name: page
 *         schema:
 *           type: integer
 *           default: 1
 *       - in: query
 *         name: limit
 *         schema:
 *           type: integer
 *           default: 10
 *       - in: query
 *         name: sort
 *         schema:
 *           type: string
 *           default: -createdAt
 *       - in: query
 *         name: status
 *         schema:
 *           type: string
 *           enum: [draft, published]
 *     responses:
 *       200:
 *         description: Success
 *         content:
 *           application/json:
 *             schema:
 *               properties:
 *                 status:
 *                   type: string
 *                 meta:
 *                   type: object
 *                 data:
 *                   type: array
 */
```

## 7. TESTING

### Unit Tests

```javascript
// test/unit/controllers/post.test.js
describe('Post Controller', () => {
  it('should get all posts with pagination', async () => {
    const req = { query: { page: 1, limit: 10 } };
    const res = { json: spy() };
    
    await postController.getAllPosts(req, res);
    
    expect(res.json.called).to.be.true;
    expect(res.json.firstCall.args[0].data).to.be.an('array');
  });
});
```

### API Tests (Postman)

```
GET /api/posts?page=1&limit=10&status=published&sort=-createdAt

Expected:
- Status 200
- meta with pagination
- data array
- RateLimit headers
```

## 8. DEPLOYMENT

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

### Docker Compose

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
      - redis

  mongo:
    image: mongo:latest
    volumes:
      - mongo-data:/data/db

  redis:
    image: redis:latest
    ports:
      - "6379:6379"

volumes:
  mongo-data:
```

## 9. PRODUCTION CHECKLIST

```
✅ Input validation (Joi)
✅ Error handling (global middleware)
✅ Logging (Winston + Morgan)
✅ Rate limiting (express-rate-limit)
✅ Security headers (helmet)
✅ Data sanitization (mongo-sanitize)
✅ Pagination (QueryBuilder)
✅ Database indexing
✅ Environment variables
✅ CORS configuration
✅ Health check endpoint
✅ Graceful shutdown
✅ Docker containerization
✅ API documentation
✅ Monitoring setup
```

## 10. PODSUMOWANIE TYGODNIA 13

Co nauczyłeś się:

**Lekcja 13.1:**
✅ Zaawansowana walidacja (Joi)  
✅ Schematy walidacji  
✅ Custom error messages  

**Lekcja 13.2:**
✅ Pagination  
✅ Filtering  
✅ Sorting  

**Lekcja 13.3:**
✅ Rate limiting  
✅ API protection  
✅ Redis integration  

**Lekcja 13.4 (dzisiaj):**
✅ Production-ready API  
✅ Security best practices  
✅ Docker deployment  

---

**Status**: 🎉 TYDZIEŃ 13 - ZAAWANSOWANY API OPANOWANY!

**Jesteś gotowy na Tygodnie 14-20 (WebSockets, Caching, Docker, Final Project)!**

---

**Godzina**: 90 min  
**Typ**: Projekt  
**Następny krok**: Tydzień 14 (WebSockets & Real-time)