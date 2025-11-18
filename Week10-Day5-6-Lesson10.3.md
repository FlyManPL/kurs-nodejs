# TYDZIEŃ 10 - DZIEŃ 5-6: Indeksy i Optymalizacja w Mongoose

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć indeksy w MongoDB
- Optymalizować queries
- Rozumieć execution plans
- Używać lean() i select()
- Benchmarkować performance

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Mongoose ✅
- MongoDB ✅
- MongoDB Compass (GUI) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Indeksy

```javascript
// Brak indeksu - skanowanie całej kolekcji
db.users.find({ email: 'john@example.com' })  // 1000ms

// Z indeksem - szybkie wyszukiwanie
db.users.find({ email: 'john@example.com' })  // 1ms
```

### 4.2 Typy Indeksów

```javascript
const schema = new Schema({
  // UNIQUE INDEX - tylko unikalne wartości
  email: { type: String, unique: true, index: true },
  
  // REGULAR INDEX - szybkie wyszukiwanie
  username: { type: String, index: true },
  
  // COMPOUND INDEX - wieloelementowy
  // np. (userId, createdAt)
  
  // TEXT INDEX - pełnotekstowe szukanie
  description: { type: String, text: true },
  
  // GEOSPATIAL INDEX - dla lokalizacji
  location: {
    type: { type: String, enum: ['Point'] },
    coordinates: [Number]
  }
});

// Ręczna definicja indeksu
schema.index({ email: 1, username: 1 });  // Compound
schema.index({ description: 'text' });     // Text
```

## 5. KROK PO KROKU

### Krok 1: Indeksy w Mongoose

**Plik: `models/User.js`**

```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  // ========================================
  // SINGLE FIELD INDEXES
  // ========================================
  
  email: {
    type: String,
    required: true,
    unique: true,  // Unique index
    index: true    // Regular index
  },
  
  username: {
    type: String,
    required: true,
    index: true  // Szybkie wyszukiwanie
  },
  
  // ========================================
  // CREATED AT - dla sortowania
  // ========================================
  createdAt: {
    type: Date,
    default: Date.now,
    index: true  // Dla zapytań sortujących
  },
  
  // ========================================
  // STATUS - dla filtrowania
  // ========================================
  status: {
    type: String,
    enum: ['active', 'inactive'],
    default: 'active',
    index: true  // Dużo filtrów na tym polu
  },
  
  // ========================================
  // TEXT INDEX - dla search
  // ========================================
  bio: {
    type: String,
    text: true  // Full-text index
  },
  
  name: {
    type: String,
    text: true
  },
  
  // ========================================
  // GEOSPATIAL
  // ========================================
  location: {
    type: {
      type: String,
      enum: ['Point'],
      default: 'Point'
    },
    coordinates: [Number]  // [longitude, latitude]
  }
});

// ========================================
// COMPOUND INDEXES (wieloelementowe)
// ========================================

// Index dla (status, createdAt) - częsta kombinacja
userSchema.index({ status: 1, createdAt: -1 });

// Index dla (username, email)
userSchema.index({ username: 1, email: 1 });

// ========================================
// OPTIONS
// ========================================

// Sparse index - nie indeksuje null
userSchema.index(
  { phone: 1 },
  { sparse: true }
);

// TTL index - auto usunięcie po czasie
userSchema.index(
  { createdAt: 1 },
  { expireAfterSeconds: 86400 }  // Usuń po 24h
);

module.exports = mongoose.model('User', userSchema);
```

### Krok 2: Query Optimization

**Plik: `controllers/userController.js`**

```javascript
const User = require('../models/User');

// ========================================
// ХУДО - bez optymalizacji
// ========================================
exports.getActiveUsers_BAD = async (req, res) => {
  // Bez indeksu, pełny skan
  const users = await User.find({ status: 'active' });
  
  // Pobiera wszystkie pola
  // Nie sortuje efektywnie
  
  res.json(users);
};

// ========================================
// DOBRZE - zoptymalizowane
// ========================================
exports.getActiveUsers_GOOD = async (req, res) => {
  // Z indeksem, szybko
  const users = await User.find({ status: 'active' })
    .select('name email createdAt -_id')  // Wybierz pola
    .sort({ createdAt: -1 })              // Index na status + createdAt
    .limit(10)                            // Limit
    .lean();                              // Plain JS objects (szybciej)
  
  res.json(users);
};

// ========================================
// TEXT SEARCH
// ========================================
exports.searchUsers = async (req, res) => {
  const { q } = req.query;
  
  // Text index na bio + name
  const results = await User.find(
    { $text: { $search: q } },
    { score: { $meta: 'textScore' } }
  )
    .sort({ score: { $meta: 'textScore' } })
    .lean();
  
  res.json(results);
};

// ========================================
// GEOSPATIAL QUERY
// ========================================
exports.getNearbyUsers = async (req, res) => {
  const { lng, lat, maxDistance } = req.query;
  
  const results = await User.find({
    location: {
      $near: {
        $geometry: {
          type: 'Point',
          coordinates: [parseFloat(lng), parseFloat(lat)]
        },
        $maxDistance: maxDistance || 5000  // 5km
      }
    }
  })
    .select('name email location -_id')
    .lean();
  
  res.json(results);
};

// ========================================
// COMPOUND QUERIES
// ========================================
exports.getRecentActiveUsers = async (req, res) => {
  // Query używa indeksu (status, createdAt)
  const users = await User.find({
    status: 'active',
    createdAt: { $gte: new Date(Date.now() - 7 * 24 * 60 * 60 * 1000) }
  })
    .select('name createdAt -_id')
    .sort({ createdAt: -1 })
    .limit(20)
    .lean();
  
  res.json(users);
};
```

### Krok 3: Explain Query Performance

**Plik: `utils/queryAnalyzer.js`**

```javascript
// Analizuj query performance

async function analyzeQuery(Model, query, options = {}) {
  const explain = await Model.find(query).explain('executionStats');
  
  return {
    docsExamined: explain.executionStats.totalDocsExamined,
    docsReturned: explain.executionStats.nReturned,
    executionTimeMS: explain.executionStats.executionStages.executionTimeMillis,
    usedIndex: explain.executionStats.executionStages.stage,
    isEfficient: explain.executionStats.totalDocsExamined <= 
                 explain.executionStats.nReturned * 10
  };
}

module.exports = analyzeQuery;
```

**Użycie:**

```javascript
// Test performance
const stats = await analyzeQuery(User, { status: 'active' });
console.log(stats);

// Output:
// {
//   docsExamined: 100,
//   docsReturned: 50,
//   executionTimeMS: 2,
//   usedIndex: 'COLLSCAN lub IXSCAN',
//   isEfficient: true
// }
```

### Krok 4: Benchmarking

**Plik: `utils/benchmark.js`**

```javascript
async function benchmark(name, fn) {
  const start = performance.now();
  await fn();
  const duration = performance.now() - start;
  
  console.log(`⏱️  ${name}: ${duration.toFixed(2)}ms`);
  return duration;
}

// Test
const User = require('../models/User');

async function runBenchmarks() {
  console.log('\n📊 Query Performance Benchmarks\n');
  
  // 1. Bez indeksu
  console.log('❌ WITHOUT INDEX:');
  await benchmark('Find active', async () => {
    await User.find({ status: 'active' });
  });
  
  // 2. Z indeksem
  console.log('\n✅ WITH INDEX:');
  await benchmark('Find active', async () => {
    await User.find({ status: 'active' });
  });
  
  // 3. Select optimization
  console.log('\n📋 SELECT OPTIMIZATION:');
  await benchmark('All fields', async () => {
    await User.find({ status: 'active' });
  });
  
  await benchmark('Selected fields', async () => {
    await User.find({ status: 'active' }).select('name email -_id');
  });
  
  // 4. Lean optimization
  console.log('\n⚡ LEAN OPTIMIZATION:');
  await benchmark('With Mongoose documents', async () => {
    await User.find({ status: 'active' });
  });
  
  await benchmark('With lean (plain objects)', async () => {
    await User.find({ status: 'active' }).lean();
  });
  
  // 5. Populate cost
  console.log('\n🔗 POPULATE COST:');
  await benchmark('Without populate', async () => {
    await User.find({ status: 'active' });
  });
  
  await benchmark('With populate', async () => {
    await User.find({ status: 'active' }).populate('posts');
  });
}

runBenchmarks();
```

### Krok 5: Best Practices

**Plik: `models/Post.js`**

```javascript
const mongoose = require('mongoose');

const postSchema = new mongoose.Schema({
  title: {
    type: String,
    required: true,
    index: true  // Search po tytule
  },
  
  content: {
    type: String,
    required: true,
    text: true  // Full-text index
  },
  
  author: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    index: true  // Filtrowanie po autorze
  },
  
  published: {
    type: Boolean,
    default: false,
    index: true  // Filtrowanie po status
  },
  
  createdAt: {
    type: Date,
    default: Date.now,
    index: true  // Sorting
  },
  
  updatedAt: {
    type: Date,
    default: Date.now
  },
  
  views: {
    type: Number,
    default: 0
  }
});

// COMPOUND INDEXES
// Najczęstsze kombinacje zapytań
postSchema.index({ author: 1, published: 1 });
postSchema.index({ published: 1, createdAt: -1 });
postSchema.index({ title: 'text', content: 'text' });

// TTL index - usuń drafty po 30 dniach
postSchema.index(
  { createdAt: 1 },
  { 
    expireAfterSeconds: 2592000,
    partialFilterExpression: { published: false }
  }
);

module.exports = mongoose.model('Post', postSchema);
```

### Krok 6: Monitoring Indeksów

**Plik: `utils/indexMonitor.js`**

```javascript
async function getIndexStats(Model) {
  const indexes = await Model.collection.getIndexes();
  
  console.log(`📊 Indexes for ${Model.modelName}:`);
  Object.entries(indexes).forEach(([name, spec]) => {
    console.log(`  • ${name}:`, spec);
  });
  
  return indexes;
}

async function rebuildIndexes(Model) {
  console.log(`🔨 Rebuilding indexes for ${Model.modelName}...`);
  await Model.collection.reIndex();
  console.log('✅ Done');
}

module.exports = {
  getIndexStats,
  rebuildIndexes
};
```

## 6. KOD DO SKOPIOWANIA

### Optymalizowany Controller

```javascript
const User = require('../models/User');

exports.getUsers = async (req, res, next) => {
  try {
    const { status, page = 1, limit = 10, search } = req.query;
    
    let query = {};
    
    if (status) query.status = status;
    if (search) query.$text = { $search: search };
    
    const skip = (page - 1) * limit;
    
    const users = await User.find(query)
      .select('name email status createdAt -_id')
      .sort({ createdAt: -1 })
      .skip(skip)
      .limit(parseInt(limit))
      .lean();
    
    const total = await User.countDocuments(query);
    
    res.json({
      data: users,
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
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Indeksy

1. Stwórz 3 indeksy
2. Sprawdź w Compass
3. Test performance

### Ćwiczenie 2: Optimizacja

1. Napisz slow query
2. Zoptymalizuj z select/lean
3. Porównaj czasy

### Ćwiczenie 3: Benchmark

1. Uruchom benchmark suite
2. Sprawdź różnice
3. Dokumentuj wyniki

## 8. CZĘSTE BŁĘDY

### Błąd 1: Za dużo indeksów

```javascript
// ❌ BŁĄD - każde pole indeksowane
schema.index({ a: 1 });
schema.index({ b: 1 });
schema.index({ c: 1 });
schema.index({ d: 1 });
// Wolne writes!

// ✅ DOBRZE
schema.index({ a: 1, b: 1 });  // Compound
schema.index({ c: 1 });
```

### Błąd 2: Zapomnienie lean

```javascript
// ❌ SŁABO - full Mongoose docs
const users = await User.find().populate('posts');

// ✅ DOBRZE - plain objects
const users = await User.find().populate('posts').lean();
```

### Błąd 3: Populate na dużych kolekcjach

```javascript
// ❌ BŁĄD - N+1 problem
const users = await User.find();  // 1000 docs
users.forEach(async u => {
  const posts = await Post.find({ author: u._id });  // 1000 queries!
});

// ✅ DOBRZE
const users = await User.find().populate('posts');  // 1 query
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Indeksy (single, compound, text)  
✅ Query optimization  
✅ select() i lean()  
✅ Benchmarking  
✅ Monitoring indeksów  

## 10. NASTĘPNA LEKCJA

**Lekcja 10.4: Sesja praktyczna**
- Pełne API z optymalizacją
- Best practices
- Production ready

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7