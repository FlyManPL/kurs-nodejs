# 📚 TYDZIEŃ 15: KOMPLETNY PRZEWODNIK - REDIS & CACHING

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 15.1 | Redis Basics & Setup | 50 min | Teoria + Praktyka |
| 3-4 | 15.2 | Caching Strategies | 55 min | Praktyka |
| 5-6 | 15.3 | Advanced Redis & Pub/Sub | 50 min | Praktyka |
| 7 | 15.4 | Sesja praktyczna (E-commerce) | 90 min | Projekt |
| **RAZEM** | | | **~4.5 godziny** | |

---

## 📖 LEKCJA 15.1: Redis Basics & Setup

**Dokumenty:** [Week15-Day1-2-Lesson15.1.md](Week15-Day1-2-Lesson15.1.md)

### Co będziesz robić:
1. Instalować Redis
2. Zrozumieć data structures
3. Podstawowe operacje
4. Cache layer implementation
5. Session management

### Główne koncepty:
- Redis in-memory store
- Key-value operations
- Data types (string, list, set, hash, sorted set)
- TTL and expiry
- Persistence options

### Projekty/Ćwiczenia:
- Redis CLI basics
- Node.js client setup
- Basic operations
- Simple cache
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 💾 LEKCJA 15.2: Caching Strategies & Performance

**Dokumenty:** [Week15-Day3-4-Lesson15.2.md](Week15-Day3-4-Lesson15.2.md)

### Co będziesz robić:
1. Implementować cache patterns
2. Zarządzać invalidation
3. Mierzyć performance
4. Benchmark operations
5. Cache warming

### Główne koncepty:
- Cache-aside pattern
- Write-through pattern
- Write-back pattern
- TTL-based invalidation
- Event-based invalidation
- LRU eviction

### Projekty/Ćwiczenia:
- Cache-aside middleware
- Performance measurement
- Cache invalidation
- Benchmark
- Statistics
- 3 ćwiczenia

### Czas: **55 minut** (10 teoria + 45 praktyka)

---

## 🔔 LEKCJA 15.3: Advanced Redis & Real-time Features

**Dokumenty:** [Week15-Day5-6-Lesson15.3.md](Week15-Day5-6-Lesson15.3.md)

### Co będziesz robić:
1. Pub/Sub messaging
2. Message queues
3. Real-time notifications
4. Distributed locks
5. Leaderboards

### Główne koncepty:
- Publisher-subscriber pattern
- Channels and subscribers
- FIFO queues
- Blocking operations
- Batch processing
- Rate limiting
- Session management
- Distributed locks

### Projekty/Ćwiczenia:
- Pub/Sub system
- Message queue
- Email queue
- Leaderboard
- Rate limiter
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 🛒 LEKCJA 15.4: Sesja praktyczna

**Dokumenty:** [Week15-Day7-Lesson15.4.md](Week15-Day7-Lesson15.4.md)

### Co będziesz robić:
1. Budować E-commerce API
2. Integrować wszystkie features
3. Queue system dla orders
4. Real-time notifications
5. Production deployment

### Struktura projektu:
```
ecommerce-api/
├── src/
│   ├── models/
│   ├── services/
│   ├── routes/
│   └── app.js
├── workers/
├── docker-compose.yml
└── .env
```

### Funkcjonalność:
- Product caching
- Shopping cart (Redis)
- Order queue
- Payment processing
- Real-time notifications
- Session management
- Performance optimization

### Czas: **90 minut** (70 kodowanie + 20 testing)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | ID | Plik |
|--------|----|----|
| 15.1 | [Week15-Day1-2-Lesson15.1.md](Week15-Day1-2-Lesson15.1.md) |
| 15.2 | [Week15-Day3-4-Lesson15.2.md](Week15-Day3-4-Lesson15.2.md) |
| 15.3 | [Week15-Day5-6-Lesson15.3.md](Week15-Day5-6-Lesson15.3.md) |
| 15.4 | [Week15-Day7-Lesson15.4.md](Week15-Day7-Lesson15.4.md) |

---

## ✅ CHECKLIST TYGODNIA 15

### Lekcja 15.1 (Redis):
- [ ] Zainstalowałem Redis
- [ ] Podłączyłem Node.js client
- [ ] Podstawowe operacje działały
- [ ] Stworzył cache layer
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 15.2 (Caching):
- [ ] Cache-aside pattern
- [ ] Benchmarking działał
- [ ] Invalidation działała
- [ ] Performance pomiary
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 15.3 (Advanced):
- [ ] Pub/Sub działało
- [ ] Queue system działał
- [ ] Notifications działały
- [ ] Rate limiter działał
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 15.4 (Projekt):
- [ ] E-commerce API stworzony
- [ ] Caching zintegrowany
- [ ] Queue system działał
- [ ] Testowałem
- [ ] Docker setup
- [ ] Projekt działa!

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 15 powinieneś umieć:

✅ **Redis Fundamentals:**
- Installation i setup
- Data types
- Basic operations
- Persistence

✅ **Caching:**
- Cache-aside pattern
- Write-through
- Invalidation strategies
- Performance measurement

✅ **Advanced Features:**
- Pub/Sub messaging
- Message queues
- Rate limiting
- Session management
- Distributed locks

✅ **Production:**
- E-commerce integration
- Queue workers
- Real-time updates
- Docker deployment

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "Redis connection refused"

```javascript
// ❌ BŁĄD - Redis nie running
const client = redis.createClient();

// ✅ DOBRZE - uruchom najpierw
// docker run -d -p 6379:6379 redis:latest
```

### "JSON serialization"

```javascript
// ❌ BŁĄD - obiekty bezpośrednio
await redis.set('data', { x: 1 });

// ✅ DOBRZE - JSON.stringify
await redis.set('data', JSON.stringify({ x: 1 }));
```

### "Memory leak w subscribers"

```javascript
// ❌ BŁĄD - subscriber nie zamknięty
const sub = redis.createClient();
sub.subscribe('channel', handler);

// ✅ DOBRZE - cleanup
process.on('exit', () => sub.disconnect());
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- redis.io - Official docs
- node-redis GitHub
- Redis commands

### Tutoriale:
- [YouTube] Redis Full Course
- [Docs] Redis Best Practices
- [Article] Caching Strategies

### Praktyka:
- Stwórz 2+ apps with Redis
- Benchmark performance
- Deploy with Docker

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 15:

**Tygodnie 16-20 czekają!**
- Lekcja 16: Docker Advanced
- Lekcja 17-18: Production Deployment
- Lekcja 19-20: Final Projects

### Przygotowanie:
1. Review Docker concepts
2. Zainstaluj Docker Desktop
3. Przygotuj deployment plan

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Zawsze cache hot data** - frequently accessed records
2. **Set reasonable TTLs** - 30min-24h zależy od data
3. **Monitor memory** - Redis is in-memory
4. **Use pub/sub for events** - broadcast updates
5. **Queue expensive operations** - don't block requests
6. **Backup Redis** - persistence matters
7. **Test failover** - cache should be optional
8. **Measure performance** - benchmark everything

---

## 🎉 PODSUMOWANIE

**Tydzień 15 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 12+ ćwiczeń
- ✅ E-commerce API z Redisem
- ✅ ~4.5 godziny nauki
- ✅ REDIS & CACHING OPANOWANY!

Czego się nauczyłeś:
- ✅ Redis data structures
- ✅ Caching patterns
- ✅ Pub/Sub & queues
- ✅ Performance optimization
- ✅ Production integration

**Jesteś gotowy na Tydzień 16-20 (Docker & Production)!**

---

**Data:** Tydzień 15 z 20 (75%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 16.1 - Docker Advanced

🚀 **Powodzenia na Tygodniu 16!** 🚀

---

## 📊 PROGRESS TRACKER

| Element | Week 15 | Status |
|---------|---------|--------|
| Redis | all operations | ✅ |
| Caching | patterns + strategies | ✅ |
| Queues | message system | ✅ |
| Pub/Sub | real-time messaging | ✅ |
| Performance | measurement | ✅ |
| Testing | integration | ✅ |
| Docker | compose ready | ✅ |

---

## 🛠️ STACK USADO W TYGODNIU 15

| Tool | Version | Purpose |
|------|---------|---------|
| Redis | latest | In-memory store |
| node-redis | ^4.0 | Node client |
| Express | ^4.18 | Web framework |
| Mongoose | ^7.0 | Database |
| Docker | latest | Containerization |

---

## 🔗 FULL NODE.JS PROGRESS

```
Tydzień 1-4:    Fundamenty ✅
Tydzień 5-8:    Express ✅
Tydzień 9-10:   MongoDB ✅
Tydzień 11:     Auth ✅
Tydzień 12:     Testing ✅
Tydzień 13:     Advanced API ✅
Tydzień 14:     WebSockets ✅
Tydzień 15:     Redis & Caching ✅
    ↓
Tydzień 16-18:  Docker & Deployment ← NASTĘPNIE
Tydzień 19-20:  Final Projects
```

---

**Gratulacje! Opanowałeś Redis i caching!** 🎉