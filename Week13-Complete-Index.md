# 📚 TYDZIEŃ 13: KOMPLETNY PRZEWODNIK - ZAAWANSOWANA API

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 13.1 | Zaawansowana walidacja (Joi) | 50 min | Teoria + Praktyka |
| 3-4 | 13.2 | Pagination, Filtering, Sorting | 55 min | Praktyka |
| 5-6 | 13.3 | Rate Limiting & API Protection | 50 min | Praktyka |
| 7 | 13.4 | Sesja praktyczna (Production API) | 90 min | Projekt |
| **RAZEM** | | | **~4.5 godziny** | |

---

## 📖 LEKCJA 13.1: Zaawansowana walidacja (Joi)

**Dokumenty:** [Week13-Day1-2-Lesson13.1.md](Week13-Day1-2-Lesson13.1.md)

### Co będziesz robić:
1. Tworzyć schematy Joi
2. Implementować middleware walidacji
3. Obsługiwać błędy walidacji
4. Custom error messages
5. Conditional validation

### Główne koncepty:
- Joi schematy
- Built-in validators
- Custom validators
- Asynchroniczna walidacja
- Conditional rules
- Error handling
- Messages customization

### Projekty/Ćwiczenia:
- User registration schema
- Post create/update schemas
- Product validation
- Order conditional validation
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 📊 LEKCJA 13.2: Pagination, Filtering, Sorting

**Dokumenty:** [Week13-Day3-4-Lesson13.2.md](Week13-Day3-4-Lesson13.2.md)

### Co będziesz robić:
1. Implementować pagination
2. Filtrować dane
3. Sortować wyniki
4. Budować QueryBuilder
5. Optymalizować queries

### Główne koncepty:
- Offset-based pagination
- Cursor-based pagination
- Filter operators ($gt, $lt, $in, etc.)
- Multi-field sorting
- QueryBuilder pattern
- Metadata responses
- Performance optimization

### Projekty/Ćwiczenia:
- Pagination helper
- Filter builder
- Sort parser
- QueryBuilder class
- API endpoint z all features
- 3 ćwiczenia

### Czas: **55 minut** (10 teoria + 45 praktyka)

---

## 🔐 LEKCJA 13.3: Rate Limiting & API Protection

**Dokumenty:** [Week13-Day5-6-Lesson13.3.md](Week13-Day5-6-Lesson13.3.md)

### Co będziesz robić:
1. Implementować rate limiting
2. Chrzcić API przed atakami
3. Używać Redis
4. Role-based limits
5. Custom key generators

### Główne koncepty:
- Rate limiting strategies
- Fixed window vs sliding
- Token bucket algorithm
- express-rate-limit
- Redis store
- Different limits per role
- Custom handlers

### Projekty/Ćwiczenia:
- General limiter
- Login protection
- Create rate limiter
- Redis limiter
- Role-based limiter
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 🚀 LEKCJA 13.4: Sesja praktyczna

**Dokumenty:** [Week13-Day7-Lesson13.4.md](Week13-Day7-Lesson13.4.md)

### Co będziesz robić:
1. Budować production API
2. Integrować wszystkie koncepty
3. Security best practices
4. Docker deployment
5. API documentation

### Struktura projektu:
```
blog-api/
├── src/
│   ├── models/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── schemas/
│   ├── utils/
│   ├── app.js
│   └── server.js
├── test/
├── Dockerfile
└── docker-compose.yml
```

### Funkcjonalność:
- Advanced validation (Joi)
- Full CRUD + Auth
- Pagination + filtering + sorting
- Rate limiting
- Security headers
- Error handling
- Logging
- Docker ready

### Czas: **90 minut** (70 kodowanie + 20 testing)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|------|
| 13.1 | [Week13-Day1-2-Lesson13.1.md](Week13-Day1-2-Lesson13.1.md) |
| 13.2 | [Week13-Day3-4-Lesson13.2.md](Week13-Day3-4-Lesson13.2.md) |
| 13.3 | [Week13-Day5-6-Lesson13.3.md](Week13-Day5-6-Lesson13.3.md) |
| 13.4 | [Week13-Day7-Lesson13.4.md](Week13-Day7-Lesson13.4.md) |

---

## ✅ CHECKLIST TYGODNIA 13

### Lekcja 13.1 (Validacja):
- [ ] Zainstalowałem Joi
- [ ] Stworzył schematy walidacji
- [ ] Implementowałem middleware
- [ ] Custom error messages
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 13.2 (Pagination):
- [ ] Implementowałem pagination
- [ ] Stworzył QueryBuilder
- [ ] Filtrowanie działające
- [ ] Sorting działające
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 13.3 (Rate Limiting):
- [ ] Zainstalowałem express-rate-limit
- [ ] Implementowałem limiters
- [ ] Login protection
- [ ] Redis integration
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 13.4 (Projekt):
- [ ] Stworzył production API
- [ ] Wszystkie features działające
- [ ] Testowałem w Postmanie
- [ ] Docker setup
- [ ] Projekt działa!

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 13 powinieneś umieć:

✅ **Validacja:**
- Joi schematy
- Custom validators
- Conditional rules
- Error messages

✅ **Query Optimization:**
- Pagination (offset + cursor)
- Filtering (multiple operators)
- Sorting (multi-field)
- QueryBuilder pattern

✅ **API Protection:**
- Rate limiting
- DDoS protection
- Role-based limits
- Redis integration

✅ **Production:**
- Security headers
- Input sanitization
- Error handling
- Docker deployment

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "Joi validation nie działa"

```javascript
// ❌ BŁĄD - brakuje abortEarly: false
schema.validate(data);

// ✅ DOBRZE
schema.validate(data, { abortEarly: false });
```

### "Pagination powolna"

```javascript
// ❌ BŁĄD - brakuje indeksu
find().sort({ createdAt: -1 }).skip(1000)

// ✅ DOBRZE - z indeksem
schema.index({ status: 1, createdAt: -1 });
```

### "Rate limiter nie działa"

```javascript
// ❌ BŁĄD - limiter po auth
app.use(auth);
app.use(limiter);

// ✅ DOBRZE - limiter przed auth
app.use(limiter);
app.use(auth);
```

### "In-memory limiter na wielu serwerach"

```javascript
// ❌ BŁĄD - każdy server osobny limit
const limiter = rateLimit({ max: 100 });

// ✅ DOBRZE - Redis
const limiter = rateLimit({ store: new RedisStore() });
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- joi.dev - Joi
- expressjs.com - Express
- mongodb.com - MongoDB

### Tutoriale:
- [YouTube] Advanced API Design
- [Docs] RESTful Best Practices
- [Article] Pagination Patterns
- [Guide] Security Checklist

### Praktyka:
- Stwórz 3+ production APIs
- Implementuj wszystkie features
- Deploy na produkcję
- Monitor performance

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 13:

**Tygodnie 14-16 czekają!**
- Lekcja 14.1-14.4: WebSockets & Real-time
- Lekcja 15.1-15.4: Caching & Performance
- Lekcja 16.1-16.4: Redis Advanced

### Przygotowanie:
1. Review Socket.IO concepts
2. Zainstaluj WebSocket libraries
3. Przygotuj test setup

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Zawsze validuj input** - nigdy nie ufaj użytkownikowi
2. **Implementuj pagination** - chrzcić serwer przed dużymi queries
3. **Rate limit zwsze** - chrzcić API przed atakami
4. **Używaj Redis** - dla distributed systems
5. **Test everything** - unit + integration + load tests
6. **Monitor production** - uptime + performance
7. **Document API** - Swagger/OpenAPI
8. **Security first** - headers, sanitization, encryption

---

## 🎉 PODSUMOWANIE

**Tydzień 13 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 12+ ćwiczeń
- ✅ Production-Grade API
- ✅ ~4.5 godziny nauki
- ✅ ZAAWANSOWANY API OPANOWANY!

Czego się nauczyłeś:
- ✅ Advanced validation
- ✅ Pagination + filtering + sorting
- ✅ Rate limiting & protection
- ✅ Production security
- ✅ Docker deployment

**Jesteś gotowy na Tydzień 14 (WebSockets & Real-time)!**

---

**Data:** Tydzień 13 z 20 (65%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 14.1 - WebSockets Basics

🚀 **Powodzenia na Tygodniu 14!** 🚀

---

## 📊 PROGRESS TRACKER

| Element | Week 13 | Status |
|---------|---------|--------|
| Validacja | Joi | ✅ |
| Pagination | QueryBuilder | ✅ |
| Rate Limiting | express-rate-limit | ✅ |
| Security | Helmet + Sanitize | ✅ |
| Testing | Unit + Integration | ✅ |
| Docker | Dockerfile + Compose | ✅ |
| Documentation | Swagger | ✅ |

---

## 🛠️ STACK USADO W TYGODNIU 13

| Tool | Version | Purpose |
|------|---------|---------|
| Express | ^4.18 | Framework |
| Joi | ^17.0 | Validation |
| Mongoose | ^7.0 | ODM |
| express-rate-limit | ^6.0 | Rate limiting |
| Redis | ^4.0 | Caching |
| Helmet | ^7.0 | Security |
| Winston | ^3.0 | Logging |
| Docker | Latest | Containerization |

---

## 🔗 FULL NODE.JS PROGRESS

```
Tydzień 1-4:    Fundamenty ✅
Tydzień 5-8:    Express ✅
Tydzień 9-10:   MongoDB ✅
Tydzień 11:     Auth ✅
Tydzień 12:     Testing ✅
Tydzień 13:     Advanced API ✅
    ↓
Tydzień 14:     WebSockets ← NASTĘPNIE
Tydzień 15:     Caching
Tydzień 16:     Performance
Tydzień 17-18:  Docker
Tydzień 19-20:  Final Project
```

---

**Gratulacje! Opanowałeś zaawansowany API design!** 🎉