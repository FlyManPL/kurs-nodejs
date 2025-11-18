# TYDZIEŃ 10 - DZIEŃ 7: Sesja praktyczna - Production Ready API

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Budować production-ready API
- Łączyć wszystkie koncepty z Tygodnia 10
- Implementować best practices
- Deployować aplikację
- Monitorować performance

## 2. CZAS POTRZEBNY

**75 minut** (60 min kodowanie + 15 min testing/deployment)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Express + Mongoose ✅
- MongoDB Atlas ✅
- Postman ✅
- Git ✅

## 4. PROJEKT: Advanced Blog API

Pełne API z:
- Zaawansowaną walidacją
- Relacjami (User → Posts → Comments)
- Optimizacją queries
- Error handling
- Rate limiting
- Logging

## 5. KROK PO KROKU

### Struktura Projektu

```
blog-api/
├── models/
│   ├── User.js
│   ├── Post.js
│   └── Comment.js
├── controllers/
│   ├── userController.js
│   ├── postController.js
│   └── commentController.js
├── routes/
│   ├── users.js
│   ├── posts.js
│   └── comments.js
├── middleware/
│   ├── auth.js
│   ├── validation.js
│   ├── errorHandler.js
│   └── rateLimit.js
├── utils/
│   ├── response.js
│   └── logger.js
├── app.js
├── server.js
├── .env
└── package.json
```

### Krok 1: Models z Validation + Hooks

**Plik: `models/User.js`**

```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcrypt');

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name required'],
    trim: true,
    minlength: 2,
    maxlength: 50
  },
  
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    match: [/@/, 'Invalid email'],
    index: true
  },
  
  password: {
    type: String,
    required: true,
    minlength: 6,
    select: false
  },
  
  bio: {
    type: String,
    maxlength: 500
  },
  
  role: {
    type: String,
    enum: ['user', 'admin'],
    default: 'user'
  },
  
  status: {
    type: String,
    enum: ['active', 'inactive'],
    default: 'active',
    index: true
  },
  
  // Relations
  posts: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Post'
  }],
  
  followers: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  }],
  
  following: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  }],
  
  createdAt: {
    type: Date,
    default: Date.now,
    index: true
  }
});

// Compound indexes
userSchema.index({ status: 1, createdAt: -1 });

// Pre-save: hash password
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

// Methods
userSchema.methods.comparePassword = async function(pwd) {
  return await bcrypt.compare(pwd, this.password);
};

userSchema.methods.toJSON = function() {
  const obj = this.toObject();
  delete obj.password;
  return obj;
};

module.exports = mongoose.model('User', userSchema);
```

**Plik: `models/Post.js`**

```javascript
const mongoose = require('mongoose');

const postSchema = new mongoose.Schema({
  title: {
    type: String,
    required: [true, 'Title required'],
    trim: true,
    minlength: 5,
    maxlength: 200,
    index: true,
    text: true
  },
  
  content: {
    type: String,
    required: true,
    minlength: 20,
    text: true
  },
  
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true,
    index: true
  },
  
  comments: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Comment'
  }],
  
  published: {
    type: Boolean,
    default: false,
    index: true
  },
  
  likes: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User'
  }],
  
  tags: {
    type: [String],
    lowercase: true,
    validate: {
      validator: (v) => v.length <= 10,
      message: 'Max 10 tags'
    }
  },
  
  createdAt: {
    type: Date,
    default: Date.now,
    index: true
  },
  
  updatedAt: {
    type: Date,
    default: Date.now
  }
});

// Compound indexes
postSchema.index({ author: 1, published: 1 });
postSchema.index({ published: 1, createdAt: -1 });
postSchema.index({ title: 'text', content: 'text' });

module.exports = mongoose.model('Post', postSchema);
```

### Krok 2: Controllers - Best Practices

**Plik: `controllers/postController.js`**

```javascript
const Post = require('../models/Post');
const User = require('../models/User');
const AppError = require('../utils/errors');

// GET all posts - optimized
exports.getAllPosts = async (req, res, next) => {
  try {
    const { page = 1, limit = 10, search, sort = '-createdAt' } = req.query;
    
    let query = { published: true };
    
    if (search) {
      query.$text = { $search: search };
    }
    
    const skip = (page - 1) * limit;
    
    const posts = await Post.find(query)
      .populate('author', 'name email -_id')
      .populate({
        path: 'comments',
        select: 'text author -_id',
        populate: { path: 'author', select: 'name -_id' }
      })
      .select('-__v')
      .sort(sort)
      .skip(skip)
      .limit(parseInt(limit))
      .lean();
    
    const total = await Post.countDocuments(query);
    
    res.json({
      status: 'success',
      data: posts,
      pagination: {
        page,
        limit,
        total,
        pages: Math.ceil(total / limit)
      }
    });
  } catch (err) {
    next(err);
  }
};

// GET single post
exports.getPost = async (req, res, next) => {
  try {
    const post = await Post.findById(req.params.id)
      .populate('author')
      .populate({
        path: 'comments',
        populate: { path: 'author' }
      });
    
    if (!post) {
      return next(new AppError('Post not found', 404));
    }
    
    res.json({ status: 'success', data: post });
  } catch (err) {
    next(err);
  }
};

// CREATE post
exports.createPost = async (req, res, next) => {
  try {
    const { title, content, tags } = req.body;
    
    if (!title || !content) {
      return next(new AppError('Title and content required', 400));
    }
    
    const post = await Post.create({
      title,
      content,
      tags: tags || [],
      author: req.user._id
    });
    
    // Add to user.posts
    await User.findByIdAndUpdate(req.user._id, {
      $push: { posts: post._id }
    });
    
    const populated = await post.populate('author');
    
    res.status(201).json({
      status: 'success',
      data: populated
    });
  } catch (err) {
    next(err);
  }
};

// UPDATE post
exports.updatePost = async (req, res, next) => {
  try {
    const post = await Post.findByIdAndUpdate(
      req.params.id,
      { ...req.body, updatedAt: Date.now() },
      { new: true, runValidators: true }
    );
    
    if (!post) {
      return next(new AppError('Post not found', 404));
    }
    
    res.json({ status: 'success', data: post });
  } catch (err) {
    next(err);
  }
};

// DELETE post
exports.deletePost = async (req, res, next) => {
  try {
    const post = await Post.findByIdAndDelete(req.params.id);
    
    if (!post) {
      return next(new AppError('Post not found', 404));
    }
    
    // Remove from user.posts
    await User.findByIdAndUpdate(post.author, {
      $pull: { posts: post._id }
    });
    
    res.json({ status: 'success', message: 'Deleted' });
  } catch (err) {
    next(err);
  }
};

// SEARCH
exports.searchPosts = async (req, res, next) => {
  try {
    const { q } = req.query;
    
    if (!q) {
      return next(new AppError('Search query required', 400));
    }
    
    const posts = await Post.find(
      { $text: { $search: q }, published: true },
      { score: { $meta: 'textScore' } }
    )
      .sort({ score: { $meta: 'textScore' } })
      .populate('author', 'name -_id')
      .lean();
    
    res.json({
      status: 'success',
      count: posts.length,
      data: posts
    });
  } catch (err) {
    next(err);
  }
};
```

### Krok 3: Middleware

**Plik: `middleware/errorHandler.js`**

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
  }
}

const errorHandler = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  
  // Validation error
  if (err.name === 'ValidationError') {
    const errors = {};
    Object.keys(err.errors).forEach(field => {
      errors[field] = err.errors[field].message;
    });
    return res.status(400).json({
      status: 'validation_error',
      errors
    });
  }
  
  // Cast error
  if (err.name === 'CastError') {
    return res.status(400).json({
      status: 'error',
      message: 'Invalid ID format'
    });
  }
  
  // Duplicate key
  if (err.code === 11000) {
    const field = Object.keys(err.keyPattern)[0];
    return res.status(400).json({
      status: 'error',
      message: `${field} already exists`
    });
  }
  
  // Default
  res.status(err.statusCode).json({
    status: 'error',
    message: err.message,
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
  });
};

module.exports = { AppError, errorHandler };
```

**Plik: `middleware/rateLimit.js`**

```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 minut
  max: 100,                   // 100 żądań per IP
  message: 'Too many requests'
});

const strictLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,  // 5 żądań dla auth
  skipSuccessfulRequests: true
});

module.exports = { limiter, strictLimiter };
```

### Krok 4: Main App

**Plik: `app.js`**

```javascript
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
require('dotenv').config();

const { limiter, strictLimiter } = require('./middleware/rateLimit');
const { errorHandler } = require('./middleware/errorHandler');
const postRoutes = require('./routes/posts');
const userRoutes = require('./routes/users');

const app = express();

// Middleware
app.use(express.json());
app.use(cors());
app.use(limiter);

// Routes
app.use('/api/posts', postRoutes);
app.use('/api/users', userRoutes);

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'OK' });
});

// Error handlers (LAST)
app.use((req, res) => {
  res.status(404).json({ error: 'Not found' });
});

app.use(errorHandler);

module.exports = app;
```

**Plik: `server.js`**

```javascript
const app = require('./app');
const mongoose = require('mongoose');
require('dotenv').config();

const PORT = process.env.PORT || 3000;

// Connect DB
mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('✅ MongoDB connected'))
  .catch(err => {
    console.error('❌ DB error:', err);
    process.exit(1);
  });

app.listen(PORT, () => {
  console.log(`🚀 Server on port ${PORT}`);
});
```

### Krok 5: Routes

**Plik: `routes/posts.js`**

```javascript
const express = require('express');
const postController = require('../controllers/postController');

const router = express.Router();

router.get('/', postController.getAllPosts);
router.get('/search', postController.searchPosts);
router.get('/:id', postController.getPost);
router.post('/', postController.createPost);
router.put('/:id', postController.updatePost);
router.delete('/:id', postController.deletePost);

module.exports = router;
```

## 6. TESTOWANIE

### Postman Requests

```
GET /api/posts?page=1&limit=10&sort=-createdAt
GET /api/posts/search?q=javascript
GET /api/posts/:id
POST /api/posts
```

## 7. DEPLOYMENT

```bash
# Build
npm run build

# Test
npm test

# Deploy (Heroku, Railway, etc)
npm run deploy
```

## 8. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 10:

**Lekcja 10.1:**
✅ Built-in validatory  
✅ Custom validatory  
✅ Pre/post hooks  

**Lekcja 10.2:**
✅ Embedding vs References  
✅ One-to-many, Many-to-many  
✅ populate()  

**Lekcja 10.3:**
✅ Indeksy  
✅ Query optimization  
✅ Benchmarking  

**Lekcja 10.4 (dzisiaj):**
✅ Production-ready API  
✅ Best practices  
✅ Error handling  
✅ Performance tuning  

---

**Godzina**: 75 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 10 - ZAAWANSOWANY MONGOOSE!

---

**Gratulacje! Opanowałeś zaawansowany Mongoose!** 🎉