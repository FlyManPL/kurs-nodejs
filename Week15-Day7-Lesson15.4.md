# TYDZIEŃ 15 - DZIEŃ 7: Sesja praktyczna - Redis-Optimized E-commerce API

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Budować production-ready API with caching
- Optymalizować performance
- Implementować queue system
- Deployować z Redisem

## 2. CZAS POTRZEBNY

**90 minut** (70 min kodowanie + 20 min testing)

## 3. PROJEKT: E-commerce API with Redis

Pełny projekt z:
- Product caching
- Shopping cart (Redis)
- Order queue
- Real-time notifications
- Session management

## 4. STRUKTURA

```
ecommerce-api/
├── src/
│   ├── models/
│   │   ├── Product.js
│   │   ├── Order.js
│   │   └── User.js
│   ├── controllers/
│   ├── routes/
│   ├── services/
│   │   ├── cache.js
│   │   ├── cart.js
│   │   └── queue.js
│   ├── app.js
│   └── server.js
├── workers/
│   └── order-worker.js
├── docker-compose.yml
└── .env
```

## 5. IMPLEMENTACJA

### Models

```javascript
// models/Product.js
const productSchema = new Schema({
  name: String,
  price: Number,
  stock: Number,
  category: String,
  description: String
});

// models/Order.js
const orderSchema = new Schema({
  user: ObjectId,
  items: [{ productId: ObjectId, quantity: Number }],
  status: { type: String, enum: ['pending', 'processing', 'shipped'] },
  total: Number,
  createdAt: { type: Date, default: Date.now }
});
```

### Cart Service (Redis)

```javascript
// services/cart.js
class CartService {
  async addToCart(userId, productId, quantity) {
    const key = `cart:${userId}`;
    const item = { productId, quantity };
    
    await redis.hSet(key, productId, JSON.stringify(item));
    await redis.expire(key, 24 * 3600);  // 24 hours
  }
  
  async getCart(userId) {
    const key = `cart:${userId}`;
    const items = await redis.hGetAll(key);
    
    return Object.values(items).map(item => JSON.parse(item));
  }
  
  async clearCart(userId) {
    await redis.del(`cart:${userId}`);
  }
}
```

### Cache Service

```javascript
// services/cache.js
class CacheService {
  async getProduct(id) {
    const cached = await redis.get(`product:${id}`);
    
    if (cached) return JSON.parse(cached);
    
    const product = await Product.findById(id);
    
    if (product) {
      await redis.setEx(`product:${id}`, 3600, JSON.stringify(product));
    }
    
    return product;
  }
  
  async invalidateProduct(id) {
    await redis.del(`product:${id}`);
  }
}
```

### Order Queue

```javascript
// services/queue.js
class OrderQueue {
  async addOrder(order) {
    await redis.rPush('orders:queue', JSON.stringify(order));
  }
  
  async processOrders() {
    while (true) {
      const order = await redis.blPop('orders:queue', 0);
      
      if (order) {
        const data = JSON.parse(order.element);
        await this.handleOrder(data);
      }
    }
  }
  
  async handleOrder(order) {
    // Process order...
    console.log(`Processing order: ${order.id}`);
  }
}
```

### API Endpoints

```javascript
// GET /products - cached
app.get('/api/products', async (req, res) => {
  const cacheKey = 'products:all';
  
  let products = await redis.get(cacheKey);
  
  if (!products) {
    products = await Product.find().limit(100);
    await redis.setEx(cacheKey, 3600, JSON.stringify(products));
  } else {
    products = JSON.parse(products);
  }
  
  res.json(products);
});

// POST /checkout - add to queue
app.post('/api/checkout', async (req, res) => {
  const order = {
    id: uuid(),
    user: req.user.id,
    items: req.body.items,
    total: req.body.total,
    createdAt: new Date()
  };
  
  await orderQueue.addOrder(order);
  
  // Clear cart
  await cartService.clearCart(req.user.id);
  
  res.status(201).json({ orderId: order.id });
});
```

## 6. DOCKER COMPOSE

```yaml
version: '3.9'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - MONGODB_URI=mongodb://mongo:27017/ecommerce
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - mongo
      - redis
  
  mongo:
    image: mongo:latest
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
  
  redis:
    image: redis:latest
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

  worker:
    build: .
    command: node workers/order-worker.js
    environment:
      - MONGODB_URI=mongodb://mongo:27017/ecommerce
      - REDIS_HOST=redis
    depends_on:
      - mongo
      - redis

volumes:
  mongo-data:
  redis-data:
```

## 7. DEPLOYMENT CHECKLIST

```
✅ Redis setup
✅ Caching layer
✅ Queue system
✅ Session management
✅ Performance optimization
✅ Docker setup
✅ Worker processes
✅ Monitoring
```

## 8. PODSUMOWANIE TYGODNIA 15

Co nauczyłeś się:

**Lekcja 15.1:**
✅ Redis basics  
✅ Data structures  
✅ Setup  

**Lekcja 15.2:**
✅ Cache patterns  
✅ Performance  
✅ Invalidation  

**Lekcja 15.3:**
✅ Pub/Sub  
✅ Queues  
✅ Advanced features  

**Lekcja 15.4 (dzisiaj):**
✅ E-commerce API  
✅ Full integration  
✅ Production ready  

---

**Status**: 🎉 TYDZIEŃ 15 - REDIS & CACHING OPANOWANY!

**Jesteś gotowy na Tydzień 16-20 (Docker, Production)!**