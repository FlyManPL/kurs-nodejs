# TYDZIEŃ 11 - DZIEŃ 1-2: Hashing haseł i bcrypt

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Zrozumieć bezpieczeństwo haseł
- Używać bcrypt do hashowania
- Porównywać hasła
- Implementować rejestrację
- Obsługiwać błędy autoryzacji

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- Express ✅
- Mongoose ✅
- bcrypt (npm install bcrypt) ✅
- Postman ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Hasła vs Hashe

```javascript
// NIGDY nie przechowuj hasła w plain text!
const user = {
  email: 'john@example.com',
  password: 'myPassword123'  // ❌ BARDZO NIEBEZPIECZNE!
};

// Przechowuj hash hasła
const user = {
  email: 'john@example.com',
  password: '$2b$10$...'  // ✅ Bezpieczny hash
};

// Hash to funkcja jednokierunkowa
// password123 → $2b$10$... (zawsze taki sam)
// ale niemożno cofnąć hash do password123
```

### 4.2 Hashing vs Encryption

```
HASHING:
- Jednokierunkowe (niemożno cofnąć)
- Dla haseł, checksumów
- bcrypt, SHA-256, MD5

ENCRYPTION:
- Dwukierunkowe (można cofnąć kluczem)
- Dla danych, którą chcemy wczytać
- AES, RSA
```

### 4.3 Salt i Rounds

```javascript
// bcrypt.genSalt(rounds)
// rounds = ile razy algorytm się iteruje
// Więcej rounds = szybciej, ale bardziej bezpieczne

const salt = await bcrypt.genSalt(10);  // 10 rounds
const hash = await bcrypt.hash(password, salt);

// $2b$10$ = bcrypt, rounds=10
// salt = losowe znaki
// hash = zaszyfrowany password
```

## 5. KROK PO KROKU

### Krok 1: Instalacja bcrypt

```bash
npm install bcrypt
```

### Krok 2: User Model z bcrypt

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
    lowercase: true,
    match: [/@/, 'Invalid email']
  },
  
  password: {
    type: String,
    required: true,
    minlength: 6,
    select: false  // Nie zwracaj w find()!
  },
  
  role: {
    type: String,
    enum: ['user', 'admin'],
    default: 'user'
  },
  
  createdAt: {
    type: Date,
    default: Date.now
  }
});

// ========================================
// PRE-SAVE HOOK: Hashuj hasło
// ========================================
userSchema.pre('save', async function(next) {
  // Jeśli hasło nie zmienione, skip
  if (!this.isModified('password')) {
    return next();
  }
  
  try {
    // Generate salt
    const salt = await bcrypt.genSalt(10);
    
    // Hash hasło z salt
    this.password = await bcrypt.hash(this.password, salt);
    
    next();
  } catch (err) {
    next(err);
  }
});

// ========================================
// INSTANCE METHOD: Porównaj hasła
// ========================================
userSchema.methods.comparePassword = async function(plainPassword) {
  // bcrypt.compare(plain, hash) → true/false
  return await bcrypt.compare(plainPassword, this.password);
};

// ========================================
// INSTANCE METHOD: Zwróć bez hasła
// ========================================
userSchema.methods.toJSON = function() {
  const obj = this.toObject();
  delete obj.password;
  return obj;
};

module.exports = mongoose.model('User', userSchema);
```

### Krok 3: Rejestracja Endpoint

**Plik: `controllers/authController.js`**

```javascript
const User = require('../models/User');

// REGISTER
exports.register = async (req, res, next) => {
  try {
    const { name, email, password, passwordConfirm } = req.body;
    
    // ========================================
    // VALIDATION
    // ========================================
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
    
    if (password.length < 6) {
      return res.status(400).json({
        status: 'error',
        message: 'Password must be at least 6 characters'
      });
    }
    
    // ========================================
    // CHECK EMAIL UNIQUENESS
    // ========================================
    const emailExists = await User.findOne({ email });
    if (emailExists) {
      return res.status(400).json({
        status: 'error',
        message: 'Email already registered'
      });
    }
    
    // ========================================
    // CREATE USER
    // ========================================
    // pre('save') hook automatycznie hashuje hasło!
    const user = await User.create({
      name,
      email,
      password
    });
    
    // ========================================
    // RESPONSE
    // ========================================
    res.status(201).json({
      status: 'success',
      message: 'User registered successfully',
      data: user.toJSON()  // Bez hasła!
    });
    
  } catch (err) {
    // Duplicate key error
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
    
    next(err);
  }
};
```

### Krok 4: Login Endpoint

**Plik: `controllers/authController.js`** - Dodaj:

```javascript
// LOGIN
exports.login = async (req, res, next) => {
  try {
    const { email, password } = req.body;
    
    // ========================================
    // VALIDATION
    // ========================================
    if (!email || !password) {
      return res.status(400).json({
        status: 'error',
        message: 'Email and password required'
      });
    }
    
    // ========================================
    // FIND USER (z hasłem!)
    // ========================================
    // select('+password') bo mamy select: false w schemacie
    const user = await User.findOne({ email }).select('+password');
    
    if (!user) {
      return res.status(401).json({
        status: 'error',
        message: 'Invalid email or password'
      });
    }
    
    // ========================================
    // PORÓWNAJ HASŁA
    // ========================================
    // comparePassword() zwraca true/false
    const isPasswordCorrect = await user.comparePassword(password);
    
    if (!isPasswordCorrect) {
      return res.status(401).json({
        status: 'error',
        message: 'Invalid email or password'
      });
    }
    
    // ========================================
    // RESPONSE
    // ========================================
    res.json({
      status: 'success',
      message: 'Login successful',
      data: user.toJSON()
    });
    
  } catch (err) {
    next(err);
  }
};
```

### Krok 5: Routes

**Plik: `routes/auth.js`**

```javascript
const express = require('express');
const authController = require('../controllers/authController');

const router = express.Router();

router.post('/register', authController.register);
router.post('/login', authController.login);

module.exports = router;
```

### Krok 6: Main App

**Plik: `app.js`**

```javascript
const express = require('express');
const mongoose = require('mongoose');
require('dotenv').config();

const authRoutes = require('./routes/auth');

const app = express();

app.use(express.json());

mongoose.connect(process.env.MONGODB_URI);

// Routes
app.use('/api/auth', authRoutes);

app.listen(3000, () => {
  console.log('🚀 Server on port 3000');
});

module.exports = app;
```

### Krok 7: Testowanie w Postmanie

**REGISTER:**

```
POST http://localhost:3000/api/auth/register
Body (JSON):
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "passwordConfirm": "password123"
}
```

**Response:**

```json
{
  "status": "success",
  "message": "User registered successfully",
  "data": {
    "_id": "...",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "user"
  }
}
```

**LOGIN:**

```
POST http://localhost:3000/api/auth/login
Body (JSON):
{
  "email": "john@example.com",
  "password": "password123"
}
```

### Krok 8: Bezpieczeństwo - Best Practices

**Plik: `middleware/securityHeaders.js`**

```javascript
const express = require('express');
const helmet = require('helmet');
const mongoSanitize = require('express-mongo-sanitize');

// npm install helmet express-mongo-sanitize

app.use(helmet());  // Set security headers
app.use(mongoSanitize());  // Sanitize data against NoSQL injection

// Rate limiting
const rateLimit = require('express-rate-limit');
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  message: 'Too many requests'
});

app.use('/api/', limiter);
```

### Krok 9: Password Reset (opcjonalnie)

```javascript
// FORGOT PASSWORD
exports.forgotPassword = async (req, res, next) => {
  try {
    const user = await User.findOne({ email: req.body.email });
    
    if (!user) {
      return res.status(404).json({
        status: 'error',
        message: 'User not found'
      });
    }
    
    // Stwórz reset token
    const resetToken = crypto.randomBytes(32).toString('hex');
    
    // Hash token i zapisz w bazie
    user.passwordResetToken = crypto
      .createHash('sha256')
      .update(resetToken)
      .digest('hex');
    
    user.passwordResetExpires = Date.now() + 10 * 60 * 1000;  // 10 min
    await user.save();
    
    // Send email z tokenem (nodemailer)
    // ...
    
    res.json({ message: 'Token sent to email' });
  } catch (err) {
    next(err);
  }
};
```

## 6. KOD DO SKOPIOWANIA

### Kompletny Auth Module

```javascript
// models/User.js
const mongoose = require('mongoose');
const bcrypt = require('bcrypt');

const schema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, unique: true, required: true },
  password: { type: String, required: true, select: false }
});

schema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 10);
  next();
});

schema.methods.comparePassword = async function(pwd) {
  return await bcrypt.compare(pwd, this.password);
};

module.exports = mongoose.model('User', schema);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Rejestracja

1. Stwórz endpoint rejestracji
2. Hashuj hasło
3. Zwróć usera bez hasła

### Ćwiczenie 2: Login

1. Stwórz endpoint logowania
2. Porównaj hasła
3. Testuj w Postmanie

### Ćwiczenie 3: Bezpieczeństwo

1. Dodaj walidacje
2. Sprawdzaj unikalne emaile
3. Obsługuj błędy

## 8. CZĘSTE BŁĘDY

### Błąd 1: Brakuje select('+password')

```javascript
// ❌ BŁĄD - hasło się nie pobierze
const user = await User.findOne({ email });

// ✅ DOBRZE
const user = await User.findOne({ email }).select('+password');
```

### Błąd 2: Vergessen pre hook

```javascript
// ❌ BŁĄD - hasło nie będzie zhashowane
userSchema.methods.setPassword = function(pwd) {
  this.password = pwd;  // Plain text!
};

// ✅ DOBRZE - automatycznie w pre('save')
```

### Błąd 3: Porównanie z == zamiast bcrypt.compare

```javascript
// ❌ BŁĄD - nigdy się nie zgodzi
if (password === this.password) { }  // plain === hash

// ✅ DOBRZE
const match = await bcrypt.compare(password, this.password);
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Hashowanie haseł (bcrypt)  
✅ Pre-save hooks  
✅ Rejestracja  
✅ Login  
✅ Porównywanie haseł  

## 10. NASTĘPNA LEKCJA

**Lekcja 11.2: JWT Authentication**
- Tworzenie tokenów
- Weryfikacja tokenów
- Refresh tokens

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4