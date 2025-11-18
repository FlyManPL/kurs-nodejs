# TYDZIEŃ 9 - DZIEŃ 7: Sesja praktyczna - Blog API z Mongoose

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć relacje między dokumentami (references)
- Używać `populate()` dla zagnieżdżonych danych
- Budować zaawansowany API
- Implementować dwukierunkowe relacje
- Testować pełny projekt

## 2. CZAS POTRZEBNY

**70 minut** (60 min kodowanie + 10 min testowanie)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- Express i Mongoose ✅
- Postman ✅
- MongoDB Atlas ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Relacje w MongoDB

```javascript
// EMBEDDING (denormalizacja) - zagnieżdżaj
const blogSchema = new Schema({
  title: String,
  comments: [{
    text: String,
    author: String
  }]
});

// REFERENCING (normalizacja) - referencje
const blogSchema = new Schema({
  title: String,
  authorId: mongoose.Schema.Types.ObjectId,  // Referencja
  commentIds: [mongoose.Schema.Types.ObjectId]
});
```

### 4.2 Population

```javascript
// Bez population
const blog = await Blog.findById(id);
// blog.authorId = ObjectId("...")

// Z population
const blog = await Blog.findById(id).populate('authorId');
// blog.authorId = { _id: "...", name: "John", ... }
```

## 5. KROK PO KROKU

### Projekt: Blog API (Users → Posts → Comments)

### Krok 1: Models

**Plik: `models/User.js`**

```javascript
const mongoose = require('mongoose');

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
  
  bio: String,
  
  // Reference do posts
  posts: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Post'
  }],
  
  createdAt: {
    type: Date,
    default: Date.now
  }
});

// Virtual: count posts
userSchema.virtual('postCount').get(function() {
  return this.posts.length;
});

module.exports = mongoose.model('User', userSchema);
```

**Plik: `models/Post.js`**

```javascript
const mongoose = require('mongoose');

const postSchema = new mongoose.Schema({
  title: {
    type: String,
    required: true,
    trim: true
  },
  
  content: {
    type: String,
    required: true
  },
  
  // Reference do autora
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  
  // Reference do komentarzy
  comments: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Comment'
  }],
  
  likes: {
    type: Number,
    default: 0
  },
  
  createdAt: {
    type: Date,
    default: Date.now
  }
});

module.exports = mongoose.model('Post', postSchema);
```

**Plik: `models/Comment.js`**

```javascript
const mongoose = require('mongoose');

const commentSchema = new mongoose.Schema({
  text: {
    type: String,
    required: true,
    maxlength: 500
  },
  
  // Reference do autora komentarza
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  
  // Reference do posta
  post: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Post',
    required: true
  },
  
  createdAt: {
    type: Date,
    default: Date.now
  }
});

module.exports = mongoose.model('Comment', commentSchema);
```

### Krok 2: User Controller

**Plik: `controllers/userController.js`**

```javascript
const User = require('../models/User');
const Post = require('../models/Post');

// CREATE user
exports.createUser = async (req, res) => {
  try {
    const user = await User.create(req.body);
    res.status(201).json({
      status: 'success',
      data: user
    });
  } catch (err) {
    res.status(400).json({
      status: 'error',
      message: err.message
    });
  }
};

// GET all users with their posts
exports.getAllUsers = async (req, res) => {
  try {
    const users = await User.find().populate('posts');
    res.json({
      status: 'success',
      count: users.length,
      data: users
    });
  } catch (err) {
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};

// GET user by ID with full details
exports.getUserById = async (req, res) => {
  try {
    const user = await User.findById(req.params.id)
      .populate({
        path: 'posts',
        populate: {
          path: 'comments'
        }
      });
    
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
  } catch (err) {
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};
```

### Krok 3: Post Controller

**Plik: `controllers/postController.js`**

```javascript
const Post = require('../models/Post');
const User = require('../models/User');
const Comment = require('../models/Comment');

// CREATE post
exports.createPost = async (req, res) => {
  try {
    const { title, content, author } = req.body;
    
    // Sprawdź czy author istnieje
    const user = await User.findById(author);
    if (!user) {
      return res.status(404).json({
        status: 'error',
        message: 'Author not found'
      });
    }
    
    // Stwórz post
    const post = await Post.create({
      title,
      content,
      author
    });
    
    // Dodaj post do user.posts
    user.posts.push(post._id);
    await user.save();
    
    const populated = await post.populate('author');
    
    res.status(201).json({
      status: 'success',
      data: populated
    });
  } catch (err) {
    res.status(400).json({
      status: 'error',
      message: err.message
    });
  }
};

// GET all posts with author
exports.getAllPosts = async (req, res) => {
  try {
    const posts = await Post.find()
      .populate('author')
      .populate('comments');
    
    res.json({
      status: 'success',
      count: posts.length,
      data: posts
    });
  } catch (err) {
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};

// GET post by ID with full details
exports.getPostById = async (req, res) => {
  try {
    const post = await Post.findById(req.params.id)
      .populate('author')
      .populate({
        path: 'comments',
        populate: {
          path: 'author'
        }
      });
    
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
  } catch (err) {
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};

// UPDATE post
exports.updatePost = async (req, res) => {
  try {
    const post = await Post.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true, runValidators: true }
    ).populate('author');
    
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
  } catch (err) {
    res.status(400).json({
      status: 'error',
      message: err.message
    });
  }
};

// DELETE post
exports.deletePost = async (req, res) => {
  try {
    const post = await Post.findByIdAndDelete(req.params.id);
    
    if (!post) {
      return res.status(404).json({
        status: 'error',
        message: 'Post not found'
      });
    }
    
    // Usuń z user.posts
    await User.findByIdAndUpdate(post.author, {
      $pull: { posts: post._id }
    });
    
    res.json({
      status: 'success',
      message: 'Post deleted'
    });
  } catch (err) {
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};
```

### Krok 4: Comment Controller

**Plik: `controllers/commentController.js`**

```javascript
const Comment = require('../models/Comment');
const Post = require('../models/Post');

// CREATE comment
exports.createComment = async (req, res) => {
  try {
    const { text, author, post } = req.body;
    
    // Sprawdź post
    const postDoc = await Post.findById(post);
    if (!postDoc) {
      return res.status(404).json({
        status: 'error',
        message: 'Post not found'
      });
    }
    
    // Stwórz komentarz
    const comment = await Comment.create({
      text,
      author,
      post
    });
    
    // Dodaj do post.comments
    postDoc.comments.push(comment._id);
    await postDoc.save();
    
    const populated = await comment
      .populate('author')
      .populate('post');
    
    res.status(201).json({
      status: 'success',
      data: populated
    });
  } catch (err) {
    res.status(400).json({
      status: 'error',
      message: err.message
    });
  }
};

// GET comments dla postu
exports.getPostComments = async (req, res) => {
  try {
    const comments = await Comment.find({ post: req.params.postId })
      .populate('author');
    
    res.json({
      status: 'success',
      count: comments.length,
      data: comments
    });
  } catch (err) {
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};

// DELETE comment
exports.deleteComment = async (req, res) => {
  try {
    const comment = await Comment.findByIdAndDelete(req.params.id);
    
    if (!comment) {
      return res.status(404).json({
        status: 'error',
        message: 'Comment not found'
      });
    }
    
    // Usuń z post.comments
    await Post.findByIdAndUpdate(comment.post, {
      $pull: { comments: comment._id }
    });
    
    res.json({
      status: 'success',
      message: 'Comment deleted'
    });
  } catch (err) {
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};
```

### Krok 5: Routes

**Plik: `routes/users.js`**

```javascript
const express = require('express');
const userController = require('../controllers/userController');

const router = express.Router();

router.post('/', userController.createUser);
router.get('/', userController.getAllUsers);
router.get('/:id', userController.getUserById);

module.exports = router;
```

**Plik: `routes/posts.js`**

```javascript
const express = require('express');
const postController = require('../controllers/postController');

const router = express.Router();

router.post('/', postController.createPost);
router.get('/', postController.getAllPosts);
router.get('/:id', postController.getPostById);
router.put('/:id', postController.updatePost);
router.delete('/:id', postController.deletePost);

module.exports = router;
```

**Plik: `routes/comments.js`**

```javascript
const express = require('express');
const commentController = require('../controllers/commentController');

const router = express.Router();

router.post('/', commentController.createComment);
router.get('/post/:postId', commentController.getPostComments);
router.delete('/:id', commentController.deleteComment);

module.exports = router;
```

### Krok 6: Main App

**Plik: `app.js`**

```javascript
const express = require('express');
const mongoose = require('mongoose');
require('dotenv').config();

const userRoutes = require('./routes/users');
const postRoutes = require('./routes/posts');
const commentRoutes = require('./routes/comments');

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(express.json());

// Connect DB
mongoose.connect(process.env.MONGODB_URI)
  .then(() => console.log('✅ MongoDB connected'))
  .catch(err => console.error('❌ DB error:', err));

// Routes
app.use('/api/users', userRoutes);
app.use('/api/posts', postRoutes);
app.use('/api/comments', commentRoutes);

// 404
app.use((req, res) => {
  res.status(404).json({
    status: 'error',
    message: 'Route not found'
  });
});

app.listen(PORT, () => {
  console.log(`
╔════════════════════════════════╗
║  📝 Blog API                   ║
╠════════════════════════════════╣
║  📍 http://localhost:${PORT}
║  📊 MongoDB connected
║  ✅ Ready to use
╚════════════════════════════════╝
  `);
});
```

## 6. TESTOWANIE W POSTMANIE

### 1. Stwórz Users

```
POST http://localhost:3000/api/users
Body:
{
  "name": "John Doe",
  "email": "john@example.com",
  "bio": "Developer"
}
```

Zapisz ID usera!

### 2. Stwórz Posts

```
POST http://localhost:3000/api/posts
Body:
{
  "title": "My First Post",
  "content": "This is great!",
  "author": "USER_ID"
}
```

Zapisz ID posta!

### 3. Stwórz Comments

```
POST http://localhost:3000/api/comments
Body:
{
  "text": "Great post!",
  "author": "USER_ID",
  "post": "POST_ID"
}
```

### 4. Pobierz z Population

```
GET http://localhost:3000/api/posts/POST_ID

// Response:
{
  "status": "success",
  "data": {
    "_id": "...",
    "title": "My First Post",
    "author": {
      "_id": "...",
      "name": "John Doe",
      "email": "john@example.com"
    },
    "comments": [
      {
        "_id": "...",
        "text": "Great post!",
        "author": {
          "_id": "...",
          "name": "John Doe"
        }
      }
    ]
  }
}
```

## 7. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 9:

**Lekcja 9.1:**
✅ MongoDB Atlas setup  
✅ CRUD w MongoDB  

**Lekcja 9.2:**
✅ Mongoose schemas  
✅ Walidacja  

**Lekcja 9.3:**
✅ REST API  
✅ Error handling  

**Lekcja 9.4 (dzisiaj):**
✅ Relacje między dokumentami  
✅ Population  
✅ Zaawansowany API  

## 8. NASTĘPNA LEKCJA

**TYDZIEŃ 10: Walidacja zaawansowana, hooks, optymalizacja**

---

**Godzina**: 70 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 9 - MONGOOSE OPANOWANY!

---

**Gratulacje! Opanowałeś MongoDB i Mongoose!** 🎉