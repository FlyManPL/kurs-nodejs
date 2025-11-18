# TYDZIEŃ 9 - DZIEŃ 3-4: Mongoose - Modele i Schematy

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Instalować i konfigurować Mongoose
- Tworzyć Schematy (Schemas)
- Tworzyć Modele (Models)
- Definiować typy pól
- Dodawać walidację

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- MongoDB Atlas (z lekcji 9.1) ✅
- VSCode
- Postman ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 MongoDB driver vs Mongoose

```javascript
// MongoDB Driver - niskopoziomowo
const { MongoClient } = require('mongodb');
const client = new MongoClient(uri);
// Brak walidacji, brak schemy

// Mongoose - ORM/ODM (Object Document Mapper)
const mongoose = require('mongoose');
// Walidacja, schemy, middleware, hooks
```

### 4.2 Schema vs Model

```javascript
// SCHEMA - struktura dokumentu
const userSchema = new mongoose.Schema({
  name: String,
  email: String,
  age: Number
});

// MODEL - klasa do pracy z bazą
const User = mongoose.model('User', userSchema);

// Relacja:
// Schema = Plan budynku
// Model  = Fabryka do tworzenia budynków
```

### 4.3 SchemaTypes

```javascript
const schema = new mongoose.Schema({
  // Podstawowe typy
  name: String,              // "John"
  age: Number,               // 30
  active: Boolean,           // true
  joinedAt: Date,            // new Date()
  
  // Array
  hobbies: [String],         // ["coding", "gaming"]
  scores: [Number],          // [90, 85, 92]
  
  // Nested object
  address: {
    street: String,
    city: String
  },
  
  // Mixed type (cokolwiek)
  metadata: mongoose.Schema.Types.Mixed,
  
  // ObjectId (referencja)
  userId: mongoose.Schema.Types.ObjectId
});
```

### 4.4 Opcje pól

```javascript
const schema = new mongoose.Schema({
  email: {
    type: String,
    required: true,           // Obowiązkowe
    unique: true,             // Unikalne
    lowercase: true,          // Zamień na małe
    trim: true,               // Usuń spacje
    match: /@/                // Regex walidacja
  },
  
  age: {
    type: Number,
    min: 0,                   // Minimum
    max: 150,                 // Maximum
    default: 0                // Wartość domyślna
  },
  
  role: {
    type: String,
    enum: ['user', 'admin'],  // Dozwolone wartości
    default: 'user'
  }
});
```

## 5. KROK PO KROKU

### Krok 1: Setup

```bash
npm install mongoose
npm install -D nodemon
```

### Krok 2: .env (jeśli jeszcze nie ma)

```env
MONGODB_URI=mongodb+srv://admin:PASSWORD@cluster.mongodb.net/app?retryWrites=true&w=majority
PORT=3000
```

### Krok 3: Connection Setup

**Plik: `db.js`**

```javascript
const mongoose = require('mongoose');
require('dotenv').config();

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGODB_URI);
    console.log('✅ Connected to MongoDB with Mongoose');
  } catch (err) {
    console.error('❌ Connection error:', err.message);
    process.exit(1);
  }
};

module.exports = connectDB;
```

### Krok 4: Prosty Schema i Model

**Plik: `models/Product.js`**

```javascript
const mongoose = require('mongoose');

// ========================================
// SCHEMA
// ========================================
const productSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, 'Product name is required'],
    trim: true,
    maxlength: [100, 'Name too long']
  },
  
  description: {
    type: String,
    required: false
  },
  
  price: {
    type: Number,
    required: true,
    min: [0, 'Price cannot be negative']
  },
  
  stock: {
    type: Number,
    required: true,
    default: 0
  },
  
  category: {
    type: String,
    enum: ['Electronics', 'Books', 'Clothing'],
    required: true
  },
  
  inStock: {
    type: Boolean,
    default: true
  },
  
  createdAt: {
    type: Date,
    default: Date.now
  }
});

// ========================================
// MODEL
// ========================================
const Product = mongoose.model('Product', productSchema);

module.exports = Product;
```

### Krok 5: User Schema z walidacją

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
    lowercase: true,
    match: [
      /^\w+([.-]?\w+)*@\w+([.-]?\w+)*(\.\w{2,3})+$/,
      'Please provide valid email'
    ]
  },
  
  password: {
    type: String,
    required: true,
    minlength: 6,
    select: false  // Nie zwracaj w find()
  },
  
  age: {
    type: Number,
    min: [0, 'Age cannot be negative'],
    max: [150, 'Age too high']
  },
  
  role: {
    type: String,
    enum: ['user', 'admin'],
    default: 'user'
  },
  
  isActive: {
    type: Boolean,
    default: true
  },
  
  createdAt: {
    type: Date,
    default: Date.now
  }
});

const User = mongoose.model('User', userSchema);

module.exports = User;
```

### Krok 6: Test App.js

**Plik: `app.js`**

```javascript
const mongoose = require('mongoose');
const Product = require('./models/Product');
const User = require('./models/User');
require('dotenv').config();

// Połącz do bazy
async function connect() {
  try {
    await mongoose.connect(process.env.MONGODB_URI);
    console.log('✅ Connected to MongoDB');
  } catch (err) {
    console.error('❌ Connection error:', err);
    process.exit(1);
  }
}

// ========================================
// CREATE - Dodaj produkty
// ========================================
async function createProducts() {
  const products = [
    {
      name: 'Laptop Dell',
      description: 'Powerful laptop',
      price: 1200,
      stock: 5,
      category: 'Electronics'
    },
    {
      name: 'JavaScript Book',
      price: 45,
      stock: 20,
      category: 'Books'
    }
  ];

  try {
    const created = await Product.insertMany(products);
    console.log('✅ Products created:', created.length);
  } catch (err) {
    console.error('❌ Error:', err.message);
  }
}

// ========================================
// READ - Pobierz produkty
// ========================================
async function readProducts() {
  try {
    const all = await Product.find();
    console.log('\n✅ All products:');
    console.log(all);

    const electronics = await Product.find({ category: 'Electronics' });
    console.log('\n✅ Electronics:');
    console.log(electronics);

    const first = await Product.findOne({ name: 'Laptop Dell' });
    console.log('\n✅ First laptop:');
    console.log(first);
  } catch (err) {
    console.error('❌ Error:', err.message);
  }
}

// ========================================
// UPDATE
// ========================================
async function updateProduct() {
  try {
    const updated = await Product.findByIdAndUpdate(
      '...',  // ID dokumentu
      { price: 1100, stock: 3 },
      { new: true, runValidators: true }  // Opcje
    );
    console.log('\n✅ Updated:', updated);
  } catch (err) {
    console.error('❌ Error:', err.message);
  }
}

// ========================================
// DELETE
// ========================================
async function deleteProduct() {
  try {
    const deleted = await Product.findByIdAndDelete('...');
    console.log('\n✅ Deleted:', deleted);
  } catch (err) {
    console.error('❌ Error:', err.message);
  }
}

// ========================================
// WALIDACJA - TEST
// ========================================
async function testValidation() {
  try {
    // ❌ Błąd - brakuje name
    const product = new Product({
      price: -10,  // ❌ Ujemna cena
      stock: 5,
      category: 'Invalid'  // ❌ Nie w enum
    });

    await product.save();
  } catch (err) {
    console.error('\n❌ Validation error (expected):');
    console.error(err.message);
  }
}

// ========================================
// MAIN
// ========================================
async function main() {
  await connect();

  console.log('\n📝 Creating products...');
  await createProducts();

  console.log('\n📖 Reading products...');
  await readProducts();

  console.log('\n⚠️ Testing validation...');
  await testValidation();

  await mongoose.connection.close();
  console.log('\n👋 Disconnected');
}

main();
```

### Krok 7: Middleware - Pre/Post Hooks

**Plik: `models/User.js`** - Dodaj:

```javascript
// ========================================
// PRE HOOK - przed zapisem
// ========================================
userSchema.pre('save', function(next) {
  console.log('📝 Pre-save hook called');
  
  // Modyfikuj dane przed zapisem
  this.email = this.email.toLowerCase();
  
  // Wywołaj next() aby kontynuować
  next();
});

// ========================================
// POST HOOK - po zapisie
// ========================================
userSchema.post('save', function(doc) {
  console.log('✅ User saved:', doc._id);
});

// ========================================
// PRE HOOK - przed find
// ========================================
userSchema.pre('find', function(next) {
  // Filtruj - nie pokazuj inactive
  this.where({ isActive: true });
  next();
});
```

### Krok 8: Custom Methods

**Plik: `models/User.js`** - Dodaj:

```javascript
// ========================================
// INSTANCE METHODS
// ========================================
userSchema.methods.sayHello = function() {
  return `Hello, I'm ${this.name}`;
};

userSchema.methods.isAdmin = function() {
  return this.role === 'admin';
};

// ========================================
// STATIC METHODS
// ========================================
userSchema.statics.findByEmail = function(email) {
  return this.findOne({ email });
};

userSchema.statics.countAdmins = async function() {
  return await this.countDocuments({ role: 'admin' });
};

// Użycie:
// const user = await User.findById('...');
// console.log(user.sayHello());           // Instance method
// console.log(user.isAdmin());

// const admin = await User.findByEmail('admin@example.com');  // Static
// const count = await User.countAdmins();
```

### Krok 9: Queries zaawansowane

**Plik: `queries.js`**

```javascript
const Product = require('./models/Product');

// ========================================
// SORTING
// ========================================
async function sortProducts() {
  // Rosnąco po cenie
  const cheap = await Product.find().sort({ price: 1 });
  
  // Malejąco po cenie
  const expensive = await Product.find().sort({ price: -1 });
}

// ========================================
// SELECT - wybierz pola
// ========================================
async function selectFields() {
  // Pokaż tylko name i price
  const products = await Product.find().select('name price');
  
  // Wyklucz price
  const products2 = await Product.find().select('-price');
}

// ========================================
// LIMIT i SKIP - paginacja
// ========================================
async function pagination() {
  const page = 1;
  const limit = 10;
  const skip = (page - 1) * limit;
  
  const products = await Product.find()
    .skip(skip)
    .limit(limit);
}

// ========================================
// COMPLEX QUERIES
// ========================================
async function complexQueries() {
  // Price between 100 and 1000
  const products = await Product.find({
    price: { $gte: 100, $lte: 1000 }
  });
  
  // Name zawiera "laptop"
  const search = await Product.find({
    name: { $regex: 'laptop', $options: 'i' }
  });
  
  // Category is one of
  const categories = await Product.find({
    category: { $in: ['Electronics', 'Books'] }
  });
}

// ========================================
// CHAINING
// ========================================
async function chainQueries() {
  const products = await Product.find({ stock: { $gt: 0 } })
    .sort({ price: -1 })
    .select('name price')
    .limit(5);
}
```

## 6. KOD DO SKOPIOWANIA

### Kompletny Model

```javascript
const mongoose = require('mongoose');

const schema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, unique: true, lowercase: true },
  password: { type: String, select: false },
  age: { type: Number, min: 0, max: 150 },
  role: { type: String, enum: ['user', 'admin'], default: 'user' },
  createdAt: { type: Date, default: Date.now }
});

schema.methods.isAdmin = function() {
  return this.role === 'admin';
};

module.exports = mongoose.model('User', schema);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Schemy

1. Stwórz schemat dla Post (tytuł, treść, autor)
2. Dodaj walidacje
3. Stwórz model

### Ćwiczenie 2: Instancje

1. Utwórz post
2. Zapisz do bazy
3. Pobierz z bazy

### Ćwiczenie 3: Metody

1. Dodaj instance method
2. Dodaj static method
3. Testuj obie

## 8. CZĘSTE BŁĘDY

### Błąd 1: Brak await

```javascript
// ❌ BŁĄD
const user = User.findById(id);  // Promise!

// ✅ DOBRZE
const user = await User.findById(id);
```

### Błąd 2: select: false ale potem chcesz pole

```javascript
// password: { select: false }

// ❌ BŁĄD
const user = await User.findById(id);
console.log(user.password);  // undefined

// ✅ DOBRZE
const user = await User.findById(id).select('+password');
```

### Błąd 3: new w Model.create()

```javascript
// ❌ BŁĄD - zbędne new
const user = await new User.create({ name: 'John' });

// ✅ DOBRZE
const user = await User.create({ name: 'John' });
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Schema definicja  
✅ Model creation  
✅ Walidacja pól  
✅ Hooks (pre/post)  
✅ Custom methods  
✅ Zaawansowane queries  

## 10. NASTĘPNA LEKCJA

**Lekcja 9.3: CRUD z Mongoose**
- REST API z Mongoose
- Error handling
- Validacja w Express

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6