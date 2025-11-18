# TYDZIEŃ 9 - DZIEŃ 5-6: CRUD z Mongoose

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć REST API z Mongoose
- Implementować CRUD operacje
- Obsługiwać błędy Mongoose
- Walidować dane w Express
- Testować w Postmanie

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- Express (z Tygodnia 7) ✅
- Mongoose (z lekcji 9.2) ✅
- Postman ✅
- MongoDB Atlas ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 CRUD Operacje w Mongoose

```javascript
// CREATE
const user = await User.create({ name: 'John' });

// READ
const users = await User.find();
const user = await User.findById(id);
const user = await User.findOne({ email });

// UPDATE
const user = await User.findByIdAndUpdate(id, data);

// DELETE
const user = await User.findByIdAndDelete(id);
```

### 4.2 Error Handling

```javascript
try {
  const user = await User.create(req.body);
  res.json(user);
} catch (err) {
  if (err.name === 'ValidationError') {
    // Błąd walidacji
    return res.status(400).json({ error: err.message });
  }
  if (err.code === 11000) {
    // Duplicate key
    return res.status(400).json({ error: 'Email already exists' });
  }
  res.status(500).json({ error: 'Server error' });
}
```

### 4.3 REST API Endpoints

```
GET    /api/users      - Pobierz wszystkich
GET    /api/users/:id  - Pobierz jednego
POST   /api/users      - Stwórz nowego
PUT    /api/users/:id  - Aktualizuj
DELETE /api/users/:id  - Usuń
```

## 5. KROK PO KROKU

### Krok 1: Setup

```bash
npm init -y
npm install express mongoose dotenv cors
npm install -D nodemon

mkdir models routes controllers middleware
code .
```

### Krok 2: .env

```env
MONGODB_URI=mongodb+srv://admin:PASSWORD@cluster.mongodb.net/app?retryWrites=true&w=majority
PORT=3000
```

### Krok 3: Mongoose Connection

**Plik: `db.js`**

```javascript
const mongoose = require('mongoose');
require('dotenv').config();

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI);
    console.log('✅ MongoDB connected');
    return mongoose;
  } catch (err) {
    console.error('❌ Connection error:', err.message);
    process.exit(1);
  }
};

module.exports = connectDB;
```

### Krok 4: User Model

**Plik: `models/User.js`**

```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name is required'],
    trim: true
  },
  
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    match: [/@/, 'Invalid email']
  },
  
  age: {
    type: Number,
    min: [0, 'Age cannot be negative'],
    max: [150, 'Age too high']
  },
  
  city: String,
  
  createdAt: {
    type: Date,
    default: Date.now
  }
});

module.exports = mongoose.model('User', userSchema);
```

### Krok 5: User Controller

**Plik: `controllers/userController.js`**

```javascript
const User = require('../models/User');

// ========================================
// GET ALL USERS
// ========================================
exports.getAllUsers = async (req, res) => {
  try {
    const users = await User.find();
    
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

// ========================================
// GET SINGLE USER
// ========================================
exports.getUserById = async (req, res) => {
  try {
    const user = await User.findById(req.params.id);
    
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
    if (err.kind === 'ObjectId') {
      return res.status(400).json({
        status: 'error',
        message: 'Invalid user ID'
      });
    }
    
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};

// ========================================
// CREATE USER
// ========================================
exports.createUser = async (req, res) => {
  try {
    const { name, email, age, city } = req.body;
    
    // Validacja w kontrolerze
    if (!name || !email) {
      return res.status(400).json({
        status: 'error',
        message: 'Name and email are required'
      });
    }
    
    // Mongoose robi dodatkową walidację
    const user = await User.create({
      name,
      email,
      age,
      city
    });
    
    res.status(201).json({
      status: 'success',
      message: 'User created',
      data: user
    });
  } catch (err) {
    // Duplicate email
    if (err.code === 11000) {
      return res.status(400).json({
        status: 'error',
        message: 'Email already exists'
      });
    }
    
    // Validation error
    if (err.name === 'ValidationError') {
      const messages = Object.values(err.errors).map(e => e.message);
      return res.status(400).json({
        status: 'error',
        message: messages.join(', ')
      });
    }
    
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};

// ========================================
// UPDATE USER
// ========================================
exports.updateUser = async (req, res) => {
  try {
    const { name, email, age, city } = req.body;
    
    const user = await User.findByIdAndUpdate(
      req.params.id,
      { name, email, age, city },
      { 
        new: true,              // Return updated document
        runValidators: true     // Run schema validators
      }
    );
    
    if (!user) {
      return res.status(404).json({
        status: 'error',
        message: 'User not found'
      });
    }
    
    res.json({
      status: 'success',
      message: 'User updated',
      data: user
    });
  } catch (err) {
    if (err.code === 11000) {
      return res.status(400).json({
        status: 'error',
        message: 'Email already exists'
      });
    }
    
    if (err.name === 'ValidationError') {
      const messages = Object.values(err.errors).map(e => e.message);
      return res.status(400).json({
        status: 'error',
        message: messages.join(', ')
      });
    }
    
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};

// ========================================
// DELETE USER
// ========================================
exports.deleteUser = async (req, res) => {
  try {
    const user = await User.findByIdAndDelete(req.params.id);
    
    if (!user) {
      return res.status(404).json({
        status: 'error',
        message: 'User not found'
      });
    }
    
    res.json({
      status: 'success',
      message: 'User deleted',
      data: user
    });
  } catch (err) {
    res.status(500).json({
      status: 'error',
      message: err.message
    });
  }
};

// ========================================
// SEARCH
// ========================================
exports.searchUsers = async (req, res) => {
  try {
    const { q, city, minAge, maxAge } = req.query;
    
    let filter = {};
    
    if (q) {
      filter.$or = [
        { name: { $regex: q, $options: 'i' } },
        { email: { $regex: q, $options: 'i' } }
      ];
    }
    
    if (city) {
      filter.city = city;
    }
    
    if (minAge || maxAge) {
      filter.age = {};
      if (minAge) filter.age.$gte = parseInt(minAge);
      if (maxAge) filter.age.$lte = parseInt(maxAge);
    }
    
    const users = await User.find(filter);
    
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
```

### Krok 6: Routes

**Plik: `routes/users.js`**

```javascript
const express = require('express');
const router = express.Router();
const userController = require('../controllers/userController');

// CRUD
router.get('/', userController.getAllUsers);
router.get('/search', userController.searchUsers);
router.get('/:id', userController.getUserById);
router.post('/', userController.createUser);
router.put('/:id', userController.updateUser);
router.delete('/:id', userController.deleteUser);

module.exports = router;
```

### Krok 7: Main App

**Plik: `app.js`**

```javascript
const express = require('express');
const connectDB = require('./db');
const userRoutes = require('./routes/users');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// ========================================
// MIDDLEWARE
// ========================================
app.use(express.json());

// ========================================
// ROUTES
// ========================================
app.use('/api/users', userRoutes);

// ========================================
// ERROR HANDLERS
// ========================================
app.use((req, res) => {
  res.status(404).json({ status: 'error', message: 'Route not found' });
});

// ========================================
// SERVER
// ========================================
async function start() {
  await connectDB();
  
  app.listen(PORT, () => {
    console.log(`
╔════════════════════════════════╗
║  🚀 API Server                 ║
╠════════════════════════════════╣
║  📍 http://localhost:${PORT}
║  🗄️  MongoDB connected
║  📦 Ready for CRUD operations
╚════════════════════════════════╝
    `);
  });
}

start();
```

### Krok 8: Testowanie

```bash
npm run dev
```

**Testy w Postmanie:**

```
GET    http://localhost:3000/api/users
GET    http://localhost:3000/api/users/REPLACE_WITH_ID
POST   http://localhost:3000/api/users
PUT    http://localhost:3000/api/users/ID
DELETE http://localhost:3000/api/users/ID
GET    http://localhost:3000/api/users/search?q=john
GET    http://localhost:3000/api/users/search?minAge=25&maxAge=35
```

### Krok 9: POST Body Example

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 30,
  "city": "Warsaw"
}
```

### Krok 10: Error Handling Middleware

**Plik: `middleware/errorHandler.js`**

```javascript
const errorHandler = (err, req, res, next) => {
  console.error('❌ Error:', err.message);
  
  if (err.name === 'ValidationError') {
    const messages = Object.values(err.errors).map(e => e.message);
    return res.status(400).json({
      status: 'error',
      message: messages.join(', ')
    });
  }
  
  if (err.code === 11000) {
    return res.status(400).json({
      status: 'error',
      message: 'Duplicate field value'
    });
  }
  
  res.status(500).json({
    status: 'error',
    message: 'Internal server error'
  });
};

module.exports = errorHandler;
```

## 6. KOD DO SKOPIOWANIA

### Kompletny REST API

```javascript
// app.js
const express = require('express');
const mongoose = require('mongoose');
require('dotenv').config();

const app = express();
app.use(express.json());

// Connect
mongoose.connect(process.env.MONGODB_URI);

// Schema
const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, unique: true, required: true }
});

// Model
const User = mongoose.model('User', userSchema);

// Routes
app.get('/api/users', async (req, res) => {
  const users = await User.find();
  res.json(users);
});

app.post('/api/users', async (req, res) => {
  try {
    const user = await User.create(req.body);
    res.status(201).json(user);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});

app.put('/api/users/:id', async (req, res) => {
  const user = await User.findByIdAndUpdate(req.params.id, req.body, { new: true });
  res.json(user);
});

app.delete('/api/users/:id', async (req, res) => {
  await User.findByIdAndDelete(req.params.id);
  res.json({ message: 'Deleted' });
});

app.listen(3000);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Pełny CRUD

1. GET all users
2. POST nowy user
3. PUT aktualizuj
4. DELETE usuń

### Ćwiczenie 2: Walidacja

1. Spróbuj POST bez email
2. Spróbuj duplicate email
3. Spróbuj wiek < 0

### Ćwiczenie 3: Zaawansowane

1. Wdróż search
2. Wdróż pagination
3. Wdróż sorting

## 8. CZĘSTE BŁĘDY

### Błąd 1: Brakuje await

```javascript
// ❌ BŁĄD
app.get('/', async (req, res) => {
  const users = User.find();  // Promise!
  res.json(users);
});

// ✅ DOBRZE
app.get('/', async (req, res) => {
  const users = await User.find();
  res.json(users);
});
```

### Błąd 2: new: true zapomniany

```javascript
// ❌ BŁĄD - zwraca stary dokument
const user = await User.findByIdAndUpdate(id, data);

// ✅ DOBRZE - zwraca nowy
const user = await User.findByIdAndUpdate(id, data, { new: true });
```

### Błąd 3: Brak try/catch

```javascript
// ❌ BŁĄD - serwer padnie na błąd
app.post('/users', async (req, res) => {
  const user = await User.create(req.body);
  res.json(user);
});

// ✅ DOBRZE
app.post('/users', async (req, res) => {
  try {
    const user = await User.create(req.body);
    res.json(user);
  } catch (err) {
    res.status(400).json({ error: err.message });
  }
});
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ REST API z Express + Mongoose  
✅ CRUD operacje  
✅ Error handling  
✅ Walidacja  
✅ Search i filtering  

## 10. NASTĘPNA LEKCJA

**Lekcja 9.4: Sesja praktyczna**
- Pełne aplikacja z relacjami
- Mongoose population
- Zaawansowany API

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7