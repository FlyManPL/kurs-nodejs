# TYDZIEŃ 15 - DZIEŃ 5-6: Advanced Redis & Real-time Features

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Używać Pub/Sub
- Implementować message queues
- Real-time notifications
- Distributed caching

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. KONCEPCJE DO NAUKI

### 3.1 Pub/Sub Pattern

```
Publisher → Channel → Subscribers
Multiple listeners for same channel
Broadcast messaging
```

### 3.2 Message Queues

```
Producer → Queue → Consumer
Reliable message delivery
Retry logic
```

## 5. KROK PO KROKU

### Krok 1: Redis Pub/Sub

```javascript
const redis = require('redis');

// ========================================
// PUBLISHER
// ========================================
const publisher = redis.createClient();
publisher.connect();

async function publishNotification(channel, message) {
  await publisher.publish(channel, message);
}

// ========================================
// SUBSCRIBER
// ========================================
const subscriber = redis.createClient();
subscriber.connect();

await subscriber.subscribe('notifications', (message) => {
  console.log(`Received: ${message}`);
});

// Usage
await publishNotification('notifications', 'New message!');
```

### Krok 2: Real-time Notifications

```javascript
const io = require('socket.io')(server);
const redis = require('redis');

const subscriber = redis.createClient();
subscriber.connect();

// Subscribe to Redis channel
await subscriber.subscribe('notifications', async (message) => {
  try {
    const data = JSON.parse(message);
    
    // Broadcast to all connected clients
    io.emit('notification', data);
  } catch (err) {
    console.error(err);
  }
});

// Publish from Express route
app.post('/api/notify', async (req, res) => {
  const message = req.body.message;
  
  await redis.publish('notifications', JSON.stringify({
    type: 'alert',
    message: message,
    timestamp: new Date()
  }));
  
  res.json({ success: true });
});
```

### Krok 3: Message Queue

**Plik: `queue/queue.js`**

```javascript
const redis = require('redis');

class Queue {
  constructor(name) {
    this.name = name;
    this.client = redis.createClient();
  }
  
  // Add job
  async add(job) {
    await this.client.rPush(
      this.name,
      JSON.stringify(job)
    );
  }
  
  // Process jobs
  async process(handler) {
    while (true) {
      // Get next job (blocking)
      const job = await this.client.blPop(this.name, 0);
      
      if (job) {
        try {
          const data = JSON.parse(job.element);
          await handler(data);
          console.log(`✅ Job processed: ${data.id}`);
        } catch (err) {
          console.error(`❌ Job failed: ${err}`);
          // Retry or save to dead letter queue
          await this.client.rPush(
            `${this.name}:failed`,
            job.element
          );
        }
      }
    }
  }
}

module.exports = Queue;
```

### Krok 4: Email Queue Example

```javascript
const Queue = require('./queue/queue');
const nodemailer = require('nodemailer');

const emailQueue = new Queue('email:jobs');

// Producer: add job
app.post('/api/users', async (req, res) => {
  const user = await User.create(req.body);
  
  // Add to queue
  await emailQueue.add({
    id: user._id,
    type: 'welcome',
    email: user.email,
    name: user.name
  });
  
  res.status(201).json(user);
});

// Consumer: process jobs
const transporter = nodemailer.createTransport({...});

emailQueue.process(async (job) => {
  if (job.type === 'welcome') {
    await transporter.sendMail({
      to: job.email,
      subject: 'Welcome!',
      html: `Hello ${job.name}`
    });
  }
});

// Start worker
// Run in separate process: node workers/email-worker.js
```

### Krok 5: Batch Processing

```javascript
class BatchQueue extends Queue {
  async processBatch(handler, batchSize = 10) {
    while (true) {
      const batch = [];
      
      for (let i = 0; i < batchSize; i++) {
        const job = await this.client.blPop(this.name, 1);
        if (job) {
          batch.push(JSON.parse(job.element));
        }
      }
      
      if (batch.length > 0) {
        await handler(batch);
      }
    }
  }
}
```

### Krok 6: Rate Limiter with Redis

```javascript
async function checkRateLimit(userId, limit = 10, window = 60) {
  const key = `ratelimit:${userId}`;
  
  const count = await redis.incr(key);
  
  if (count === 1) {
    // First request, set expiry
    await redis.expire(key, window);
  }
  
  return count <= limit;
}

// Middleware
app.use(async (req, res, next) => {
  const allowed = await checkRateLimit(req.ip, 100, 60);
  
  if (!allowed) {
    return res.status(429).json({ error: 'Too many requests' });
  }
  
  next();
});
```

### Krok 7: Leaderboard with Redis

```javascript
async function updateLeaderboard(userId, score) {
  // Add/update score
  await redis.zAdd('leaderboard', score, userId);
}

async function getTopPlayers(limit = 10) {
  return await redis.zRangeByScore('leaderboard', 0, Infinity, {
    REV: true,  // Descending
    LIMIT: { offset: 0, count: limit }
  });
}

async function getPlayerRank(userId) {
  return await redis.zRevRank('leaderboard', userId);
}
```

### Krok 8: Session Management

```javascript
async function createSession(userId, data) {
  const sessionId = require('crypto').randomBytes(16).toString('hex');
  
  await redis.setEx(
    `session:${sessionId}`,
    3600,  // 1 hour
    JSON.stringify({
      userId,
      ...data,
      createdAt: Date.now()
    })
  );
  
  return sessionId;
}

async function getSession(sessionId) {
  const data = await redis.get(`session:${sessionId}`);
  return data ? JSON.parse(data) : null;
}
```

### Krok 9: Distributed Lock

```javascript
async function acquireLock(key, ttl = 10) {
  const lockKey = `lock:${key}`;
  const lockValue = Date.now();
  
  const acquired = await redis.set(
    lockKey,
    lockValue,
    { NX: true, EX: ttl }
  );
  
  return acquired ? lockValue : null;
}

async function releaseLock(key, lockValue) {
  const lockKey = `lock:${key}`;
  const current = await redis.get(lockKey);
  
  // Only release if we own it
  if (current === lockValue.toString()) {
    await redis.del(lockKey);
  }
}
```

### Krok 10: Production Setup

```javascript
// redis.js - Connection pool
const redis = require('redis');

const client = redis.createClient({
  host: process.env.REDIS_HOST || 'localhost',
  port: process.env.REDIS_PORT || 6379,
  password: process.env.REDIS_PASSWORD,
  
  socket: {
    reconnectStrategy: (retries) => {
      return Math.min(retries * 50, 500);
    }
  },
  
  retry_strategy: (options) => {
    if (options.error && options.error.code === 'ECONNREFUSED') {
      console.error('Redis connection refused');
    }
    if (options.total_retry_time > 1000 * 60 * 60) {
      return new Error('Retry time exhausted');
    }
    return Math.min(options.attempt * 100, 3000);
  }
});

client.on('error', (err) => console.error('Redis error:', err));
client.on('connect', () => console.log('✅ Redis connected'));
client.on('reconnecting', () => console.log('♻️  Redis reconnecting'));

client.connect().catch(console.error);

module.exports = client;
```

## 6. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Pub/Sub messaging  
✅ Message queues  
✅ Real-time notifications  
✅ Distributed locks  
✅ Leaderboards  

---

**Godzina**: 50 min  
**Typ**: Praktyczna