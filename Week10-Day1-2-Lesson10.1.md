# TYDZIEŃ 10 - DZIEŃ 1-2: Walidacja zaawansowana w Mongoose

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć built-in walidatory
- Tworzyć custom validatory
- Używać pre/post hooks
- Walidować relacje
- Obsługiwać błędy walidacji

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- Mongoose (z lekcji 9) ✅
- MongoDB Atlas ✅
- VSCode ✅
- Postman ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Built-in Validatory

```javascript
const schema = new Schema({
  // required - pole obowiązkowe
  name: { type: String, required: true },
  
  // minlength, maxlength
  email: { 
    type: String, 
    minlength: 5, 
    maxlength: 100 
  },
  
  // min, max - dla liczb
  age: { type: Number, min: 0, max: 150 },
  
  // enum - tylko podane wartości
  role: { type: String, enum: ['user', 'admin'] },
  
  // match - regex validation
  phone: { type: String, match: /^\d{9}$/ },
  
  // custom validator
  password: {
    type: String,
    validate: {
      validator: function(v) { return v.length >= 6; },
      message: 'Password must be at least 6 characters'
    }
  }
});
```

### 4.2 Custom Validators

```javascript
// Asynchroniczny validator
schema.path('email').validate(async function(v) {
  const user = await User.findOne({ email: v });
  return !user;  // Zwróć true jeśli email nie istnieje
}, 'Email already exists');

// Z kontekstem dokumentu
schema.path('confirmPassword').validate(function(v) {
  return this.password === v;
}, 'Passwords must match');
```

### 4.3 Pre/Post Hooks

```javascript
// Pre hook - przed zapisem
schema.pre('save', async function(next) {
  // this to dokument
  this.email = this.email.toLowerCase();
  next();
});

// Post hook - po zapisie
schema.post('save', function(doc) {
  console.log('User saved:', doc._id);
});

// Obsługa błędów
schema.post('save', function(error, doc, next) {
  if (error.name === 'ValidationError') {
    next(new Error('Custom error message'));
  } else {
    next(error);
  }
});
```

## 5. KROK PO KROKU

### Krok 1: User Model - Built-in Validators

**Plik: `models/User.js`**

```javascript
const mongoose = require('mongoose');
const validator = require('email-validator');  // npm install email-validator

const userSchema = new mongoose.Schema({
  // ========================================
  // REQUIRED
  // ========================================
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
    // Built-in email validation
    validate: {
      validator: function(v) {
        return validator.validate(v);
      },
      message: 'Invalid email format'
    }
  },
  
  // ========================================
  // LENGTH VALIDATION
  // ========================================
  username: {
    type: String,
    required: true,
    minlength: [3, 'Username too short (min 3)'],
    maxlength: [20, 'Username too long (max 20)']
  },
  
  password: {
    type: String,
    required: true,
    minlength: [6, 'Password must be at least 6 chars'],
    select: false  // Nie zwracaj w find()
  },
  
  // ========================================
  // NUMBER VALIDATION
  // ========================================
  age: {
    type: Number,
    min: [0, 'Age cannot be negative'],
    max: [150, 'Age seems unrealistic'],
    validate: {
      validator: Number.isInteger,
      message: 'Age must be an integer'
    }
  },
  
  // ========================================
  // ENUM VALIDATION
  // ========================================
  role: {
    type: String,
    enum: {
      values: ['user', 'admin', 'moderator'],
      message: 'Invalid role: {VALUE}'
    },
    default: 'user'
  },
  
  status: {
    type: String,
    enum: ['active', 'inactive', 'banned'],
    default: 'active'
  },
  
  // ========================================
  // REGEX VALIDATION
  // ========================================
  phone: {
    type: String,
    validate: {
      validator: function(v) {
        return /^\+?[0-9\s\-\(\)]{9,}$/.test(v);
      },
      message: 'Invalid phone number'
    }
  },
  
  // ========================================
  // CUSTOM VALIDATORS
  // ========================================
  website: {
    type: String,
    validate: {
      validator: function(v) {
        if (!v) return true;  // Optional
        return /^https?:\/\/.+/.test(v);
      },
      message: 'Website must start with http:// or https://'
    }
  },
  
  bio: {
    type: String,
    maxlength: [500, 'Bio too long'],
    validate: {
      validator: function(v) {
        // Bez spam Keywords
        const spam = ['viagra', 'casino', 'lottery'];
        return !spam.some(word => v.toLowerCase().includes(word));
      },
      message: 'Bio contains spam keywords'
    }
  },
  
  // ========================================
  // CONDITIONAL VALIDATION
  // ========================================
  newsletter: {
    type: Boolean,
    default: false
  },
  
  newsletterEmail: {
    type: String,
    validate: {
      validator: function(v) {
        // Jeśli newsletter = true, email musi być
        if (this.newsletter && !v) {
          return false;
        }
        return true;
      },
      message: 'Newsletter email required if newsletter is enabled'
    }
  },
  
  createdAt: {
    type: Date,
    default: Date.now
  }
});

module.exports = mongoose.model('User', userSchema);
```

### Krok 2: Product Model - Advanced Validators

**Plik: `models/Product.js`**

```javascript
const mongoose = require('mongoose');

const productSchema = new mongoose.Schema({
  name: {
    type: String,
    required: true,
    trim: true,
    unique: true
  },
  
  // ========================================
  // CUSTOM VALIDATOR Z BAZĄ
  // ========================================
  sku: {
    type: String,
    required: true,
    unique: true,
    validate: {
      validator: async function(v) {
        const count = await Product.countDocuments({ sku: v });
        return count === 0;
      },
      message: 'SKU already exists'
    }
  },
  
  // ========================================
  // PRICE VALIDATION
  // ========================================
  price: {
    type: Number,
    required: true,
    min: [0, 'Price cannot be negative'],
    validate: {
      validator: function(v) {
        return v > 0;
      },
      message: 'Price must be greater than 0'
    }
  },
  
  // ========================================
  // CONDITIONAL - salePrice
  // ========================================
  salePrice: {
    type: Number,
    validate: {
      validator: function(v) {
        if (!v) return true;  // Optional
        // Sale price musi być mniejsze niż regular price
        return v < this.price;
      },
      message: 'Sale price must be less than regular price'
    }
  },
  
  // ========================================
  // ARRAY VALIDATORS
  // ========================================
  tags: {
    type: [String],
    validate: {
      validator: function(v) {
        return v.length <= 10;  // Max 10 tags
      },
      message: 'Maximum 10 tags allowed'
    }
  },
  
  categories: {
    type: [String],
    enum: ['Electronics', 'Books', 'Clothing', 'Food'],
    required: true,
    validate: {
      validator: function(v) {
        return v.length > 0;
      },
      message: 'At least one category required'
    }
  },
  
  // ========================================
  // STOCK VALIDATION
  // ========================================
  stock: {
    type: Number,
    required: true,
    min: 0,
    validate: {
      validator: Number.isInteger,
      message: 'Stock must be an integer'
    }
  },
  
  description: {
    type: String,
    minlength: [10, 'Description too short'],
    maxlength: [1000, 'Description too long']
  },
  
  rating: {
    type: Number,
    min: 0,
    max: 5,
    validate: {
      validator: function(v) {
        return v % 0.5 === 0;  // Only 0.5, 1, 1.5, etc
      },
      message: 'Rating must be in 0.5 increments'
    }
  }
});

module.exports = mongoose.model('Product', productSchema);
```

### Krok 3: Pre/Post Hooks

**Plik: `models/User.js`** - Dodaj:

```javascript
// ========================================
// PRE HOOKS - przed operacją
// ========================================

// Hash password przed zapisem
userSchema.pre('save', async function(next) {
  // Jeśli hasło nie zmienione, skip
  if (!this.isModified('password')) {
    return next();
  }
  
  try {
    const bcrypt = require('bcrypt');
    const salt = await bcrypt.genSalt(10);
    this.password = await bcrypt.hash(this.password, salt);
    next();
  } catch (err) {
    next(err);
  }
});

// Trim whitespace
userSchema.pre('save', function(next) {
  this.name = this.name.trim();
  this.email = this.email.trim();
  next();
});

// Waliduj unique fields (custom)
userSchema.pre('save', async function(next) {
  if (this.isModified('username')) {
    const existing = await User.findOne({ username: this.username });
    if (existing && existing._id !== this._id) {
      throw new Error('Username already exists');
    }
  }
  next();
});

// ========================================
// POST HOOKS - po operacji
// ========================================

userSchema.post('save', function(doc) {
  console.log(`✅ User saved: ${doc._id}`);
});

// Obsługa duplicate key error
userSchema.post('save', function(error, doc, next) {
  if (error.code === 11000) {
    const field = Object.keys(error.keyPattern)[0];
    next(new Error(`${field} already exists`));
  } else {
    next(error);
  }
});

// ========================================
// PRE UPDATE
// ========================================

userSchema.pre('findByIdAndUpdate', async function(next) {
  const update = this.getUpdate();
  
  // Hash password if updated
  if (update.password) {
    const bcrypt = require('bcrypt');
    const salt = await bcrypt.genSalt(10);
    update.password = await bcrypt.hash(update.password, salt);
  }
  
  next();
});

// Custom method do porównania haseł
userSchema.methods.comparePassword = async function(password) {
  const bcrypt = require('bcrypt');
  return await bcrypt.compare(password, this.password);
};
```

### Krok 4: Obsługa Validation Errors

**Plik: `middleware/validationHandler.js`**

```javascript
const handleValidationError = (err, req, res, next) => {
  // Mongoose Validation Error
  if (err.name === 'ValidationError') {
    const errors = {};
    
    Object.keys(err.errors).forEach(field => {
      errors[field] = err.errors[field].message;
    });
    
    return res.status(400).json({
      status: 'validation_error',
      errors: errors
    });
  }
  
  // Cast Error (Invalid ObjectId)
  if (err.name === 'CastError') {
    return res.status(400).json({
      status: 'error',
      message: 'Invalid ID format'
    });
  }
  
  // Duplicate Key
  if (err.code === 11000) {
    const field = Object.keys(err.keyPattern)[0];
    return res.status(400).json({
      status: 'error',
      message: `${field} already exists`
    });
  }
  
  next(err);
};

module.exports = handleValidationError;
```

### Krok 5: Controllers - Proper Error Handling

**Plik: `controllers/userController.js`**

```javascript
const User = require('../models/User');

exports.createUser = async (req, res, next) => {
  try {
    const user = await User.create(req.body);
    
    res.status(201).json({
      status: 'success',
      data: user
    });
  } catch (err) {
    next(err);  // Przekaż do error handler
  }
};

exports.updateUser = async (req, res, next) => {
  try {
    // runValidators - uruchamia walidatory przy update!
    const user = await User.findByIdAndUpdate(
      req.params.id,
      req.body,
      { 
        new: true,
        runValidators: true  // WAŻNE!
      }
    );
    
    if (!user) {
      return res.status(404).json({ error: 'User not found' });
    }
    
    res.json({
      status: 'success',
      data: user
    });
  } catch (err) {
    next(err);
  }
};

exports.loginUser = async (req, res, next) => {
  try {
    const { email, password } = req.body;
    
    if (!email || !password) {
      return res.status(400).json({
        error: 'Email and password required'
      });
    }
    
    // Użyj select('+password') bo mamy select: false
    const user = await User.findOne({ email }).select('+password');
    
    if (!user) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    // Porównaj hasła
    const isMatch = await user.comparePassword(password);
    
    if (!isMatch) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    res.json({
      status: 'success',
      data: { id: user._id, email: user.email }
    });
  } catch (err) {
    next(err);
  }
};
```

### Krok 6: Express App z Error Handler

**Plik: `app.js`**

```javascript
const express = require('express');
const mongoose = require('mongoose');
const validationHandler = require('./middleware/validationHandler');
require('dotenv').config();

const app = express();

app.use(express.json());

// Connect
mongoose.connect(process.env.MONGODB_URI);

// Routes
app.use('/api/users', require('./routes/users'));

// Error handlers (PORZĄDEK!)
app.use(validationHandler);

// Catch-all error handler
app.use((err, req, res, next) => {
  console.error(err);
  
  res.status(err.status || 500).json({
    status: 'error',
    message: err.message
  });
});

app.listen(3000);
```

## 6. KOD DO SKOPIOWANIA

### Kompletny User Model

```javascript
const mongoose = require('mongoose');

const schema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Name required'],
    minlength: 2,
    maxlength: 50
  },
  
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    validate: {
      validator: (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v),
      message: 'Invalid email'
    }
  },
  
  password: {
    type: String,
    required: true,
    minlength: 6,
    select: false
  },
  
  age: {
    type: Number,
    min: 0,
    max: 150
  }
});

// Hash password
schema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  const bcrypt = require('bcrypt');
  this.password = await bcrypt.hash(this.password, 10);
  next();
});

// Compare
schema.methods.comparePassword = async function(pwd) {
  const bcrypt = require('bcrypt');
  return await bcrypt.compare(pwd, this.password);
};

module.exports = mongoose.model('User', schema);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Built-in Validators

1. Stwórz model z 5+ walidatorami
2. Testuj każdy walidator
3. Sprawdź error messages

### Ćwiczenie 2: Custom Validators

1. Dodaj custom validatora
2. Testuj walidatora
3. Upewnij się że error message jest jasny

### Ćwiczenie 3: Pre/Post Hooks

1. Dodaj pre hook do transformacji danych
2. Dodaj post hook do logowania
3. Testuj obie sytuacje

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie runValidators

```javascript
// ❌ BŁĄD - walidatory nie będą uruchamiane!
const user = await User.findByIdAndUpdate(id, data);

// ✅ DOBRZE
const user = await User.findByIdAndUpdate(id, data, { runValidators: true });
```

### Błąd 2: next() bez parametru w hook

```javascript
// ❌ BŁĄD - hook się wiesza
userSchema.pre('save', function() {
  // nie ma next()
});

// ✅ DOBRZE
userSchema.pre('save', function(next) {
  // coś
  next();
});
```

### Błąd 3: Walidator zwraca Error zamiast true/false

```javascript
// ❌ BŁĄD
validate: {
  validator: function(v) {
    return new Error('Bad');
  }
}

// ✅ DOBRZE
validate: {
  validator: function(v) {
    return v > 0;
  },
  message: 'Must be positive'
}
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Built-in validatory  
✅ Custom validatory  
✅ Pre/post hooks  
✅ Error handling  
✅ Conditional validation  

## 10. NASTĘPNA LEKCJA

**Lekcja 10.2: Relacje i Embedding**
- References vs Embedding
- populate() zaawansowany
- Two-way relationships

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4