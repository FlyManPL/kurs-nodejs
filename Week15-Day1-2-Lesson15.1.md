# TYDZIEŃ 15 - DZIEŃ 1-2: Redis Basics & Setup

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Instalować i uruchamiać Redis
- Zrozumieć Redis data structures
- Używać Redis w Node.js
- Implementować cache layer
- Optimalizować wydajność

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- Redis (npm install redis) ✅
- Redis Desktop Manager (optional) ✅
- Postman ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Co to Redis?

```
Redis = Remote Dictionary Server
- In-memory data store
- Ultra-fast (microseconds)
- Key-value store
- Support untuk data structures
- Persistence options
```

### 4.2 Redis Data Types

```
- String: "hello"
- Number: 42
- List: [1, 2, 3]
- Set: {a, b, c}
- Hash: { key: value }
- Sorted Set: { score: member }
```

### 4.3 Use Cases

```
- Caching (most common)
- Sessions
- Queues
- Leaderboards
- Real-time analytics
- Rate limiting
```

## 5. KROK PO KROKU

### Krok 1: Instalacja Redis

**Windows (Docker):**

```bash
docker run -d -p 6379:6379 redis:latest
```

**Linux/Mac:**

```bash
brew install redis
redis-server
```

**Verify:**

```bash
redis-cli ping
# Output: PONG
```

### Krok 2: Node.js Redis Client

```bash
npm install redis
```

### Krok 3: Prosty Redis Setup

**Plik: `redis-client.js`**

```javascript
const redis = require('redis');

// ========================================
// CREATE CLIENT
// ========================================
const client = redis.createClient({
  host: 'localhost',
  port: 6379
});

client.on('error', err => console.log('Redis error:', err));
client.on('connect', () => console.log('Redis connected'));

// ========================================
// CONNECT
// ========================================
client.connect();

module.exports = client;
```

### Krok 4: Basic Operations (Async/Await)

```javascript
const client = require('./redis-client');

// ========================================
// SET & GET
// ========================================
async function basicOps() {
  // Set value
  await client.set('name', 'John');
  
  // Get value
  const name = await client.get('name');
  console.log(name);  // "John"
  
  // Set with expiry (10 seconds)
  await client.setEx('session', 10, 'user123');
  
  // Check existence
  const exists = await client.exists('name');
  console.log(exists);  // 1 (true)
  
  // Delete
  await client.del('name');
}

basicOps();
```

### Krok 5: Data Structures

```javascript
// ========================================
// LISTS
// ========================================
await client.lPush('queue', 'task1');
await client.lPush('queue', 'task2');

const tasks = await client.lRange('queue', 0, -1);
console.log(tasks);  // ['task2', 'task1']

// ========================================
// SETS (unique values)
// ========================================
await client.sAdd('users', 'alice');
await client.sAdd('users', 'bob');
await client.sAdd('users', 'alice');  // duplicate

const users = await client.sMembers('users');
console.log(users);  // ['bob', 'alice']

// ========================================
// HASHES
// ========================================
await client.hSet('user:1', 'name', 'John');
await client.hSet('user:1', 'age', 30);

const userData = await client.hGetAll('user:1');
console.log(userData);  // { name: 'John', age: '30' }

// ========================================
// SORTED SETS (leaderboard)
// ========================================
await client.zAdd('leaderboard', 100, 'alice');
await client.zAdd('leaderboard', 200, 'bob');
await client.zAdd('leaderboard', 150, 'charlie');

// Get top 3
const top3 = await client.zRangeByScore('leaderboard', 0, 300, {
  REV: true,
  LIMIT: { offset: 0, count: 3 }
});
console.log(top3);  // ['bob', 'charlie', 'alice']
```

### Krok 6: Cache Layer Middleware

**Plik: `middleware/cache.js`**

```javascript
const redis = require('./redis-client');

// ========================================
// CACHE MIDDLEWARE
// ========================================
const cacheMiddleware = (req, res, next) => {
  // Only cache GET requests
  if (req.method !== 'GET') {
    return next();
  }
  
  // Create cache key from URL
  const key = `cache:${req.originalUrl}`;
  
  // Check if exists in cache
  redis.get(key, async (err, data) => {
    if (err) {
      console.error('Cache error:', err);
      return next();
    }
    
    if (data) {
      // Found in cache
      console.log(`Cache hit: ${key}`);
      return res.json(JSON.parse(data));
    }
    
    // Not in cache, continue to controller
    next();
  });
};

module.exports = cacheMiddleware;
```

### Krok 7: Cache Invalidation

```javascript
// Helper to set cache
async function setCacheData(key, data, ttl = 3600) {
  await client.setEx(key, ttl, JSON.stringify(data));
}

// Helper to get cache
async function getCacheData(key) {
  const data = await client.get(key);
  return data ? JSON.parse(data) : null;
}

// Helper to delete cache
async function deleteCacheData(key) {
  await client.del(key);
}

// Usage
app.get('/api/users', async (req, res) => {
  try {
    const cacheKey = 'users:all';
    
    // Try cache first
    let users = await getCacheData(cacheKey);
    
    if (!users) {
      // Fetch from DB
      users = await User.find();
      
      // Store in cache for 1 hour
      await setCacheData(cacheKey, users, 3600);
    }
    
    res.json(users);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});

// Invalidate cache on create
app.post('/api/users', async (req, res) => {
  try {
    const user = await User.create(req.body);
    
    // Clear cache
    await deleteCacheData('users:all');
    
    res.status(201).json(user);
  } catch (err) {
    res.status(500).json({ error: err.message });
  }
});
```

### Krok 8: Session Storage

```javascript
const session = require('express-session');
const RedisStore = require('connect-redis').default;

const sessionMiddleware = session({
  store: new RedisStore({ client }),
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { 
    secure: false,  // true for HTTPS
    maxAge: 1000 * 60 * 60 * 24  // 24 hours
  }
});

app.use(sessionMiddleware);

app.get('/', (req, res) => {
  if (req.session.userId) {
    res.send(`Welcome back, ${req.session.userId}!`);
  } else {
    req.session.userId = 'user123';
    res.send('Session created');
  }
});
```

### Krok 9: Rate Limiting with Redis

```javascript
const rateLimit = require('express-rate-limit');
const RedisStore = require('rate-limit-redis');

const limiter = rateLimit({
  store: new RedisStore({
    client: client,
    prefix: 'rl:',  // Rate limit prefix
  }),
  windowMs: 15 * 60 * 1000,  // 15 minutes
  max: 100,
  message: 'Too many requests'
});

app.use('/api/', limiter);
```

### Krok 10: Production Setup

**Plik: `config/redis.js`**

```javascript
const redis = require('redis');

const client = redis.createClient({
  host: process.env.REDIS_HOST || 'localhost',
  port: process.env.REDIS_PORT || 6379,
  password: process.env.REDIS_PASSWORD,
  db: process.env.REDIS_DB || 0,
  socket: {
    reconnectStrategy: (retries) => {
      if (retries > 10) return new Error('Max retries exceeded');
      return retries * 100;  // Exponential backoff
    }
  }
});

client.on('error', err => console.error('Redis error:', err));
client.on('connect', () => console.log('✅ Redis connected'));

client.connect().catch(console.error);

module.exports = client;
```

## 6. KOD DO SKOPIOWANIA

### Kompletny Setup

```javascript
const redis = require('redis');
const express = require('express');

const client = redis.createClient();
const app = express();

client.connect();

async function setCacheData(key, data, ttl = 3600) {
  await client.setEx(key, ttl, JSON.stringify(data));
}

async function getCacheData(key) {
  const data = await client.get(key);
  return data ? JSON.parse(data) : null;
}

app.get('/data', async (req, res) => {
  let data = await getCacheData('mydata');
  
  if (!data) {
    data = { value: 'expensive operation' };
    await setCacheData('mydata', data);
  }
  
  res.json(data);
});

app.listen(3000);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Basic Operations

1. SET/GET values
2. Expire keys
3. Delete keys

### Ćwiczenie 2: Data Structures

1. Lists
2. Sets
3. Hashes

### Ćwiczenie 3: Caching

1. Cache API response
2. Cache invalidation
3. TTL management

## 8. CZĘSTE BŁĘDY

### Błąd 1: Brakuje await/async

```javascript
// ❌ BŁĄD
const value = client.get('key');

// ✅ DOBRZE
const value = await client.get('key');
```

### Błąd 2: JSON serialization

```javascript
// ❌ BŁĄD
await client.set('user', { name: 'John' });

// ✅ DOBRZE
await client.set('user', JSON.stringify({ name: 'John' }));
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Redis installation  
✅ Key-value operations  
✅ Data structures  
✅ Caching layer  
✅ Session storage  

## 10. NASTĘPNA LEKCJA

**Lekcja 15.2: Caching Strategies & Performance**
- Cache patterns
- Invalidation strategies
- Performance optimization

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4