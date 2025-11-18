# 📚 TYDZIEŃ 12: KOMPLETNY PRZEWODNIK - TESTING, ENV VARIABLES, ERROR HANDLING

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 12.1 | Environment Variables (.env) | 45 min | Teoria + Praktyka |
| 3-4 | 12.2 | Unit Testing (Mocha + Chai) | 55 min | Praktyka |
| 5-6 | 12.3 | Error Handling & Logging | 55 min | Praktyka |
| 7 | 12.4 | Sesja praktyczna (Production API) | 90 min | Projekt |
| **RAZEM** | | | **~4 godziny** | |

---

## 📖 LEKCJA 12.1: Environment Variables i Konfiguracja

**Dokumenty:** [Week12-Day1-2-Lesson12.1.md](Week12-Day1-2-Lesson12.1.md)

### Co będziesz robić:
1. Tworzyć .env files
2. Ładować zmienne środowiskowe
3. Konfigurować różne środowiska
4. Chrzcić sensitive data
5. Zarządzać konfiguracją

### Główne koncepty:
- process.env variables
- dotenv package
- .env vs .env.example
- .env.development vs .env.production
- .gitignore best practices
- Config module pattern
- Environment-specific loading

### Projekty/Ćwiczenia:
- Setup .env file
- Create config/env.js
- Multiple environments
- JWT config
- CORS config
- 3 ćwiczenia

### Czas: **45 minut** (10 teoria + 35 praktyka)

---

## 🧪 LEKCJA 12.2: Unit Testing (Mocha + Chai)

**Dokumenty:** [Week12-Day3-4-Lesson12.2.md](Week12-Day3-4-Lesson12.2.md)

### Co będziesz robić:
1. Instalować Mocha + Chai
2. Pisać unit testy
3. Testować funkcje
4. Testować modele
5. Pisać assertions

### Główne koncepty:
- Test framework (Mocha)
- Assertion library (Chai)
- describe() i it()
- before/beforeEach/after/afterEach
- Chai assertions (expect, should)
- Test structure
- Mocking i fixtures
- Test runners

### Projekty/Ćwiczenia:
- Math utils tests
- User model tests
- CRUD tests
- Validation tests
- 3 ćwiczenia

### Czas: **55 minut** (10 teoria + 45 praktyka)

---

## 🛡️ LEKCJA 12.3: Error Handling i Logging

**Dokumenty:** [Week12-Day5-6-Lesson12.3.md](Week12-Day5-6-Lesson12.3.md)

### Co będziesz robić:
1. Tworzyć custom error classes
2. Implementować error handler
3. Logować z Winston
4. Używać Morgan
5. Struktura logging

### Główne koncepty:
- Error types (ValidationError, NotFoundError, etc.)
- Error handler middleware
- Try/catch patterns
- Winston logger
- Log levels (error, warn, info, debug)
- Morgan HTTP logging
- Async error wrapper
- Error stack traces

### Projekty/Ćwiczenia:
- Custom error classes
- Global error handler
- Winston setup
- Morgan middleware
- Structured logging
- 3 ćwiczenia

### Czas: **55 minut** (10 teoria + 45 praktyka)

---

## 🚀 LEKCJA 12.4: Sesja praktyczna

**Dokumenty:** [Week12-Day7-Lesson12.4.md](Week12-Day7-Lesson12.4.md)

### Co będziesz robić:
1. Budować production-ready API
2. Tworzyć integration testy
3. Wdrażać na produkcję
4. Monitorować aplikację
5. Dokumentować kod

### Struktura projektu:
```
blog-api/
├── src/
│   ├── config/env.js
│   ├── models/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── utils/
│   ├── app.js
│   └── server.js
├── test/
│   ├── unit/
│   └── integration/
├── logs/
├── .env
├── .env.example
├── .env.test
└── .gitignore
```

### Funkcjonalność:
- Complete Blog API
- Full CRUD operations
- User authentication
- Error handling
- Request logging
- Unit tests
- Integration tests
- Graceful shutdown
- Docker ready

### Czas: **90 minut** (70 kodowanie + 20 testing/deployment)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|------|
| 12.1 | [Week12-Day1-2-Lesson12.1.md](Week12-Day1-2-Lesson12.1.md) |
| 12.2 | [Week12-Day3-4-Lesson12.2.md](Week12-Day3-4-Lesson12.2.md) |
| 12.3 | [Week12-Day5-6-Lesson12.3.md](Week12-Day5-6-Lesson12.3.md) |
| 12.4 | [Week12-Day7-Lesson12.4.md](Week12-Day7-Lesson12.4.md) |

---

## ✅ CHECKLIST TYGODNIA 12

### Lekcja 12.1 (Environment):
- [ ] Stworzył .env file
- [ ] Załadował dotenv
- [ ] Stworzył config/env.js
- [ ] Testował różne NODE_ENV
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 12.2 (Testing):
- [ ] Zainstalowałem Mocha + Chai
- [ ] Napisałem unit testy
- [ ] Testowałem funkcje
- [ ] Testowałem modele
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 12.3 (Error Handling):
- [ ] Stworzył custom errors
- [ ] Implementowałem error handler
- [ ] Zainstalowałem Winston
- [ ] Setupowałem logging
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 12.4 (Projekt):
- [ ] Stworzył production API
- [ ] Napisałem integration testy
- [ ] Deployowałem aplikację
- [ ] Testowałem full flow
- [ ] Projekt działa!

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 12 powinieneś umieć:

✅ **Environment Variables:**
- .env file management
- Multiple environments
- Configuration pattern
- Secret management
- .gitignore

✅ **Testing:**
- Unit testing (Mocha + Chai)
- Test structure
- Assertions
- Model testing
- Test fixtures

✅ **Error Handling:**
- Custom error classes
- Global error middleware
- Error recovery
- Error logging
- User-friendly responses

✅ **Logging:**
- Winston setup
- Log levels
- HTTP logging (Morgan)
- Structured logging
- Log files

✅ **Production:**
- Environment setup
- Testing strategy
- Error handling
- Logging strategy
- Deployment ready

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "Zmienne ze .env undefined"

```javascript
// ❌ BŁĄD - brakuje require dotenv
const port = process.env.PORT;  // undefined

// ✅ DOBRZE - załaduj dotenv
require('dotenv').config();
const port = process.env.PORT;  // 3000
```

### ".env w git!"

```bash
# ❌ BŁĄD
git add .env

# ✅ DOBRZE - w .gitignore
.env
.env.local
```

### "Test timeout"

```javascript
// ❌ BŁĄD - test timeout
it('should create user', async () => {
  await User.create({ name: 'John' });
});

// ✅ DOBRZE - ustaw timeout w .mocharc.json
{
  "timeout": 10000
}
```

### "Error handler nie last"

```javascript
// ❌ BŁĄD
app.use(errorHandler);
app.use(routes);

// ✅ DOBRZE
app.use(routes);
app.use(errorHandler);  // Last!
```

### "Log levels nie skonfigurowany"

```javascript
// ❌ BŁĄD - loguje wszystko
logger.debug('detail');  // Zawsze widoczny

// ✅ DOBRZE - respektuje LOG_LEVEL
LOG_LEVEL=warn npm start  // debug ukryty
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- npmjs.com/package/dotenv - dotenv
- mochajs.org - Mocha
- www.chaijs.com - Chai
- github.com/winstonjs/winston - Winston

### Tutoriale:
- [YouTube] Node.js Testing
- [Docs] Jest vs Mocha
- [Article] Best Practices
- [Guide] Environment Setup

### Praktyka:
- Stwórz 3+ test suites
- Testuj models + APIs
- Implementuj full logging
- Deployuj na produkcję

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 12:

**Tygodnie 13-14 czekają!**
- Zaawansowana walidacja
- RESTful best practices
- Rate limiting
- Caching

### Przygotowanie:
1. Review testing concepts
2. Zainstaluj dodatkowe libraries
3. Przygotuj test environment

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Testuj zawsze** - unit + integration + e2e
2. **Environment variables** - nigdy hard-code secrets
3. **Error handling** - informuj użytkownika
4. **Logging matters** - debug production issues
5. **Monitoruj metryki** - response time, errors
6. **Graceful shutdown** - close connections
7. **Documentation** - API docs (Swagger)
8. **Security headers** - CORS, CSP, etc.

---

## 🎉 PODSUMOWANIE

**Tydzień 12 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 12+ ćwiczeń
- ✅ Production Blog API
- ✅ ~4 godziny nauki
- ✅ TESTING & LOGGING OPANOWANY!

Czego się nauczyłeś:
- ✅ Environment variables
- ✅ Unit testing
- ✅ Error handling
- ✅ Logging (Winston + Morgan)
- ✅ Production deployment

**Jesteś gotowy na Tygodnie 13-14 (Advanced API)!**

---

**Data:** Tydzień 12 z 20 (60%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 13.1 - Zaawansowana walidacja

🚀 **Powodzenia na Tygodniu 13!** 🚀

---

## 📊 DEVELOPMENT STACK CHECKLIST

| Element | Week | Opanowany? |
|---------|------|-----------|
| Node.js Fundamentals | 1-2 | ✅ |
| Async/Await | 3-4 | ✅ |
| NPM | 5-6 | ✅ |
| Express | 7-8 | ✅ |
| MongoDB | 9-10 | ✅ |
| Authentication | 11 | ✅ |
| Testing | 12 | ✅ |
| Advanced API | 13-14 | ⏳ |
| WebSockets | 15 | ⏳ |
| Caching | 16 | ⏳ |
| Docker | 17-18 | ⏳ |
| Project | 19-20 | ⏳ |

---

## 🛠️ NARZĘDZIA Z TYGODNIA 12

| Narzędzie | Zastosowanie |
|-----------|--------------|
| dotenv | Environment variables |
| Mocha | Test framework |
| Chai | Assertions |
| Winston | Logging |
| Morgan | HTTP logging |
| Supertest | HTTP testing |

---

## 🔗 PROGRESJA NAUKI

```
Tydzień 1-4:    Fundamenty ✅
Tydzień 5-8:    Express ✅
Tydzień 9-11:   Database & Auth ✅
Tydzień 12:     Testing & Config ✅
    ↓
Tydzień 13-14:  Advanced API ← NASTĘPNIE
Tydzień 15-16:  Real-time & Caching
Tydzień 17-18:  Docker & Deployment
Tydzień 19-20:  Final Project
```

---

**Gratulacje! Opanowałeś testowanie i logging!** 🎉