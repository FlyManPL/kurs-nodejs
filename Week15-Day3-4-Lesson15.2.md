# TYDZIEŃ 15 - DZIEŃ 3-4: Caching Strategies & Performance

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Implementować cache patterns
- Optymalizować wydajność
- Zarządzać cache invalidation
- Mierzyć performance

## 2. CZAS POTRZEBNY

**55 minut** (10 min teoria + 45 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js + Redis ✅
- Express ✅
- Mongoose ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Cache Patterns

```
WRITE-THROUGH:
App → Cache → Database

WRITE-BACK:
App → Cache (async write)

CACHE-ASIDE:
App checks cache, if miss queries DB
```

### 4.2 Invalidation Strategies

```
- TTL-based: automatic expiry
- Event-based: on data change
- Manual: explicit delete
- LRU: evict least recently used
```

## 5. KROK PO KROKU

### Krok 1: Cache-Aside Pattern

**Plik: `utils/cache.js`**

```javascript
const redis = require('./redis-client');

class CacheManager {
  constructor(ttl = 3600) {
    this.ttl = ttl;
  }
  
  // Get from cache or fetch
  async getOrFetch(key, fetchFn) {
    try {
      // Try cache
      const cached = await redis.get(key);
      if (cached) {
        console.log(`Cache hit: ${key}`);
        return JSON.parse(cached);
      }
      
      // Cache miss, fetch
      console.log(`Cache miss: ${key}`);
      const data = await fetchFn();
      
      // Store in cache
      await redis.setEx(key, this.ttl, JSON.stringify(data));
      return data;
    } catch (err) {
      console.error('Cache error:', err);
      return await fetchFn();  // Fallback
    }
  }
  
  // Invalidate
  async invalidate(key) {
    await redis.del(key);
  }
  
  // Batch invalidate
  async invalidatePattern(pattern) {
    const keys = await redis.keys(pattern);
    if (keys.length > 0) {
      await redis.del(keys);
    }
  }
}

module.exports = new CacheManager();
```

### Krok 2: Cache-Aside with Express

```javascript
// controllers/userController.js
const cache = require('../utils/cache');
const User = require('../models/User');

exports.getUser = async (req, res) => {
  try {
    const cacheKey = `user:${req.params.id}`;
    
    const user = await cache.getOrFetch(cacheKey, () => 
      User.findById(req.params.id)
    );
    
    res.json(user);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

exports.updateUser = async (req, res) => {
  try {
    const user = await User.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true }
    );
    
    // Invalidate cache
    const cacheKey = `user:${req.params.id}`;
    await cache.invalidate(cacheKey);
    
    res.json(user);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};
```

### Krok 3: Write-Through Pattern

```javascript
class WriteThrough {
  async create(key, data) {
    // Write to DB
    const result = await saveToDB(data);
    
    // Then write to cache
    await redis.setEx(key, this.ttl, JSON.stringify(result));
    
    return result;
  }
  
  async update(key, data) {
    // Update DB
    const result = await updateDB(data);
    
    // Update cache
    await redis.setEx(key, this.ttl, JSON.stringify(result));
    
    return result;
  }
  
  async delete(key) {
    // Delete from DB
    await deleteFromDB(key);
    
    // Delete from cache
    await redis.del(key);
  }
}
```

### Krok 4: List Caching

```javascript
// Cache paginated results
exports.getUsers = async (req, res) => {
  try {
    const { page = 1, limit = 10 } = req.query;
    const cacheKey = `users:page:${page}:limit:${limit}`;
    
    const users = await cache.getOrFetch(cacheKey, () =>
      User.find()
        .skip((page - 1) * limit)
        .limit(limit)
    );
    
    res.json(users);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};

// Invalidate list cache on any change
exports.createUser = async (req, res) => {
  try {
    const user = await User.create(req.body);
    
    // Invalidate all user list caches
    await cache.invalidatePattern('users:page:*');
    
    res.status(201).json(user);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
};
```

### Krok 5: Performance Measurement

**Plik: `middleware/metrics.js`**

```javascript
const redis = require('../redis-client');

// Middleware to measure response time
const metricsMiddleware = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', async () => {
    const duration = Date.now() - start;
    
    // Record in Redis
    await redis.lPush('metrics:response_times', duration);
    
    // Keep only last 1000
    await redis.lTrim('metrics:response_times', 0, 999);
    
    console.log(`${req.method} ${req.path} - ${duration}ms`);
  });
  
  next();
};

module.exports = metricsMiddleware;
```

### Krok 6: Cache Warming

```javascript
// Pre-load popular data
async function warmCache() {
  console.log('Warming cache...');
  
  // Popular posts
  const posts = await Post.find().limit(10);
  for (let post of posts) {
    const key = `post:${post._id}`;
    await redis.setEx(key, 3600, JSON.stringify(post));
  }
  
  console.log('✅ Cache warmed');
}

// Run on startup
app.listen(3000, () => {
  warmCache();
});
```

### Krok 7: Benchmark

**Plik: `benchmark.js`**

```javascript
const redis = require('./redis-client');
const User = require('./models/User');

async function benchmark() {
  // Without cache
  console.time('Without cache');
  for (let i = 0; i < 100; i++) {
    await User.findById('123456');
  }
  console.timeEnd('Without cache');  // ~2-3 seconds
  
  // With cache
  console.time('With cache');
  for (let i = 0; i < 100; i++) {
    const cached = await redis.get('user:123456');
    if (!cached) {
      const user = await User.findById('123456');
      await redis.set('user:123456', JSON.stringify(user));
    }
  }
  console.timeEnd('With cache');  // ~10-50ms
}

benchmark();
```

### Krok 8: Cache Statistics

```javascript
async function getCacheStats() {
  const info = await redis.info('stats');
  
  // Parse Redis info
  const stats = {};
  info.split('\r\n').forEach(line => {
    if (!line.startsWith('#')) {
      const [key, value] = line.split(':');
      stats[key] = value;
    }
  });
  
  return stats;
}

app.get('/api/cache/stats', async (req, res) => {
  const stats = await getCacheStats();
  res.json(stats);
});
```

### Krok 9: Cache Invalidation Events

```javascript
const EventEmitter = require('events');
const events = new EventEmitter();

// Invalidate on user update
events.on('user:updated', async (userId) => {
  await redis.del(`user:${userId}`);
  await redis.del('users:page:*');
});

// Trigger from controller
exports.updateUser = async (req, res) => {
  const user = await User.findByIdAndUpdate(req.params.id, req.body);
  events.emit('user:updated', user._id);
  res.json(user);
};
```

### Krok 10: Redis Pub/Sub for Cache Invalidation

```javascript
// Subscriber
const subscriber = redis.duplicate();
subscriber.connect();

subscriber.subscribe('cache:invalidate', (message) => {
  console.log(`Invalidating: ${message}`);
  redis.del(message);
});

// Publisher
exports.updateUser = async (req, res) => {
  const user = await User.findByIdAndUpdate(req.params.id, req.body);
  
  // Publish to all subscribers
  await redis.publish('cache:invalidate', `user:${user._id}`);
  
  res.json(user);
};
```

## 6. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Cache patterns  
✅ Invalidation strategies  
✅ Performance measurement  
✅ Cache warming  
✅ Benchmarking  

## 7. NASTĘPNA LEKCJA

**Lekcja 15.3: Advanced Redis & Real-time Features**
- Pub/Sub
- Message queues
- Real-time updates

---

**Godzina**: 55 min  
**Typ**: Praktyczna