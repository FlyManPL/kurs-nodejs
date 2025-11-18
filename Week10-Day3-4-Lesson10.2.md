# TYDZIEŃ 10 - DZIEŃ 3-4: Relacje i Embedding w Mongoose

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Rozumieć embedding vs references
- Implementować one-to-many relacje
- Implementować many-to-many relacje
- Używać populate() zaawansowany
- Optymalizować queries

## 2. CZAS POTRZEBNY

**55 minut** (10 min teoria + 45 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Mongoose ✅
- MongoDB ✅
- Postman ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Embedding vs References

```javascript
// EMBEDDING (denormalizacja)
// Zagnieżdż powiązane dane wewnątrz dokumentu
const blogSchema = new Schema({
  title: String,
  comments: [{
    text: String,
    author: String,
    date: Date
  }]
});

// ✅ Dobre dla: komentarze, adresy, małe dane
// ❌ Złe dla: duże tabele, częste updates

// REFERENCES (normalizacja)
// Przechowuj tylko ID powiązanego dokumentu
const blogSchema = new Schema({
  title: String,
  commentIds: [{
    type: Schema.Types.ObjectId,
    ref: 'Comment'
  }]
});

// ✅ Dobre dla: duże relacje, niezależne dokumenty
// ❌ Złe dla: wiele queries
```

### 4.2 Typy Relacji

```
One-to-One:    User → Profile
One-to-Many:   User → Posts (1 user, wiele postów)
Many-to-Many:  Course ↔ Student (wielu kursów, wielu studentów)
```

## 5. KROK PO KROKU

### Krok 1: One-to-Many z Embedding

**Plik: `models/BlogPost.js`**

```javascript
const mongoose = require('mongoose');

const commentSchema = new mongoose.Schema({
  text: {
    type: String,
    required: true,
    maxlength: 500
  },
  author: String,
  rating: { type: Number, min: 1, max: 5 },
  createdAt: { type: Date, default: Date.now }
});

const postSchema = new mongoose.Schema({
  title: {
    type: String,
    required: true
  },
  content: {
    type: String,
    required: true
  },
  author: String,
  
  // EMBEDDING - komentarze wewnątrz
  comments: [commentSchema],
  
  createdAt: { type: Date, default: Date.now }
});

// Metoda do dodawania komentarza
postSchema.methods.addComment = function(text, author) {
  this.comments.push({ text, author });
  return this.save();
};

// Metoda do usuwania komentarza
postSchema.methods.removeComment = function(commentId) {
  this.comments.id(commentId).remove();
  return this.save();
};

module.exports = mongoose.model('Post', postSchema);
```

**Testowanie:**

```javascript
const post = new Post({
  title: 'My Post',
  content: 'Content here',
  author: 'John'
});

await post.save();

// Dodaj komentarz
await post.addComment('Great post!', 'Alice');

// Pobierz
const post = await Post.findById(id);
console.log(post.comments);  // Array komentarzy
```

### Krok 2: One-to-Many z References

**Plik: `models/User.js`** i `models/Post.js`**

```javascript
// models/User.js
const userSchema = new mongoose.Schema({
  name: String,
  email: String,
  
  // REFERENCE - tylko ID
  posts: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Post'
  }]
});

// models/Post.js
const postSchema = new mongoose.Schema({
  title: String,
  content: String,
  
  // REFERENCE - autor
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  }
});

module.exports = mongoose.model('Post', postSchema);
```

**Testowanie:**

```javascript
// Stwórz posta
const post = await Post.create({
  title: 'My Post',
  author: userId
});

// Dodaj do user.posts
await User.findByIdAndUpdate(userId, {
  $push: { posts: post._id }
});

// Pobierz z populate - SINGLE LEVEL
const user = await User.findById(userId).populate('posts');
console.log(user.posts);  // Full post objects
```

### Krok 3: Nested Populate

**Plik: `controllers/userController.js`**

```javascript
// Scenario: User → Posts → Comments (zagnieżdżone)

// NESTED POPULATE
exports.getUserWithPosts = async (req, res) => {
  try {
    const user = await User.findById(req.params.id)
      .populate({
        path: 'posts',
        populate: {
          path: 'comments'
        }
      });
    
    res.json(user);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

// MULTI-LEVEL
exports.getUserFull = async (req, res) => {
  const user = await User.findById(req.params.id)
    .populate({
      path: 'posts',
      select: 'title content',  // Wybierz pola
      options: { limit: 5, sort: { createdAt: -1 } },  // Options
      populate: {
        path: 'author',
        select: 'name email'
      }
    });
  
  res.json(user);
};

// CONDITIONAL POPULATE
exports.getUserOptional = async (req, res) => {
  let query = User.findById(req.params.id);
  
  if (req.query.includePosts) {
    query = query.populate('posts');
  }
  
  const user = await query;
  res.json(user);
};
```

### Krok 4: Many-to-Many

**Plik: `models/Course.js` i `models/Student.js`**

```javascript
// models/Course.js
const courseSchema = new mongoose.Schema({
  name: String,
  description: String,
  
  // MANY-TO-MANY: wiele studentów
  students: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Student'
  }]
});

// models/Student.js
const studentSchema = new mongoose.Schema({
  name: String,
  email: String,
  
  // MANY-TO-MANY: wiele kursów
  courses: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Course'
  }]
});

// Metoda do enrollowania
courseSchema.methods.enrollStudent = async function(studentId) {
  if (!this.students.includes(studentId)) {
    this.students.push(studentId);
    await this.save();
  }
  
  // Dodaj kurs do studenta
  await Student.findByIdAndUpdate(studentId, {
    $push: { courses: this._id }
  });
};
```

### Krok 5: Populate z Opcjami

```javascript
// LIMIT i SORT
const user = await User.findById(id)
  .populate({
    path: 'posts',
    options: {
      limit: 5,
      sort: { createdAt: -1 }
    }
  });

// MATCH (filtruj)
const user = await User.findById(id)
  .populate({
    path: 'posts',
    match: { published: true },
    select: 'title -_id'
  });

// MULTIPLE POPULATE
const user = await User.findById(id)
  .populate('posts')
  .populate('followers')
  .populate('following');

// CHAINING
const user = await User.findById(id)
  .populate('posts')
  .populate({ path: 'posts', populate: 'comments' });
```

### Krok 6: Virtual Populate

```javascript
// Nie chowaj IDs, ale calculate count
const userSchema = new Schema({
  name: String,
  // posts NIE SĄ w schemacie
});

userSchema.virtual('posts', {
  ref: 'Post',
  localField: '_id',
  foreignField: 'author'
});

// Użycie
const user = await User.findById(id)
  .populate('posts');
// user.posts będzie wypełniony
```

### Krok 7: Lean Query

```javascript
// Regular - full Mongoose document
const posts = await Post.find().populate('author');
// posts[0].author.name OK
// posts[0].save() OK

// Lean - plain object (szybciej!)
const posts = await Post.find().populate('author').lean();
// posts[0].author.name OK
// posts[0].save() NIE DZIAŁA!

// Użyj lean dla GET (read-only)
// Nie używaj lean dla PUT/DELETE
```

### Krok 8: Aggregate Pipeline

```javascript
// ZAAWANSOWANY - MongoDB aggregation
const results = await Post.aggregate([
  {
    $lookup: {
      from: 'users',
      localField: 'author',
      foreignField: '_id',
      as: 'authorData'
    }
  },
  {
    $unwind: '$authorData'
  },
  {
    $match: { 'authorData.role': 'admin' }
  }
]);
```

## 6. KOD DO SKOPIOWANIA

### Blog API Controller

```javascript
const User = require('../models/User');
const Post = require('../models/Post');

// Pobierz usera z postami
exports.getUserWithPosts = async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id)
      .populate({
        path: 'posts',
        select: 'title content createdAt',
        options: { sort: { createdAt: -1 } }
      });
    
    res.json({ status: 'success', data: user });
  } catch (err) {
    next(err);
  }
};

// Pobierz post z autorem i komentarzami
exports.getPost = async (req, res, next) => {
  try {
    const post = await Post.findById(req.params.id)
      .populate('author', 'name email')
      .populate('comments');
    
    res.json({ status: 'success', data: post });
  } catch (err) {
    next(err);
  }
};
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Embedding

1. Stwórz model z embedded schema
2. Dodaj dane
3. Query z embedded danych

### Ćwiczenie 2: References

1. Stwórz relacje User ↔ Posts
2. Populate w query
3. Test z Postmana

### Ćwiczenie 3: Nested Populate

1. User → Posts → Comments
2. Nested populate
3. Verify struktura

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie ref

```javascript
// ❌ BŁĄD - nie będzie working populate
author: mongoose.Schema.Types.ObjectId

// ✅ DOBRZE
author: {
  type: mongoose.Schema.Types.ObjectId,
  ref: 'User'  // WAŻNE!
}
```

### Błąd 2: Embedding dużych danych

```javascript
// ❌ BŁĄD - duży array wewnątrz
const post = {
  title: 'Post',
  allComments: [...]  // 10,000 docs? NO!
}

// ✅ DOBRZE - references
author: { type: ObjectId, ref: 'Comment' }
```

### Błąd 3: Populate bez lean

```javascript
// ❌ Wolne dla wielu dokumentów
const posts = await Post.find().populate('author');

// ✅ Szybsze dla read-only
const posts = await Post.find().populate('author').lean();
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Embedding vs References  
✅ One-to-Many relacje  
✅ Many-to-Many relacje  
✅ populate() zaawansowany  
✅ Nested populate  
✅ Virtual populate  

## 10. NASTĘPNA LEKCJA

**Lekcja 10.3: Indeksy i Optymalizacja**
- Indeksowanie pól
- Query optimization
- Benchmarking

---

**Godzina**: 55 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6