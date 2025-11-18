# 📚 TYDZIEŃ 7: KOMPLETNY PRZEWODNIK - EXPRESS.JS BASICS

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 7.1 | Podstawy Express.js | 40 min | Teoria + Praktyka |
| 3-4 | 7.2 | Routing i parametry | 45 min | Praktyka |
| 5-6 | 7.3 | Response handling | 45 min | Praktyka |
| 7 | 7.4 | Sesja praktyczna (Blog API) | 60 min | Projekt |
| **RAZEM** | | | **~3.5 godziny** | |

---

## 📖 LEKCJA 7.1: Podstawy Express.js

**Dokumenty:** [Week7-Day1-2-Lesson7.1.md](Week7-Day1-2-Lesson7.1.md)

### Co będziesz robić:
1. Instalować i konfigurować Express
2. Tworzyć prosty serwer HTTP
3. Rozumieć metody HTTP (GET, POST, PUT, DELETE)
4. Definiować route handlers
5. Obsługiwać żądania i odpowiedzi

### Główne koncepty:
- Express - web framework
- HTTP metody - GET, POST, PUT, DELETE, PATCH
- Route handler - (req, res) => {}
- req - request object
- res - response object
- Status codes - 200, 201, 400, 404, 500

### Projekty/Ćwiczenia:
- Prosty serwer Express
- Todo CRUD API
- Query i path parametry
- Error handling
- 3 ćwiczenia

### Czas: **40 minut** (10 teoria + 30 praktyka)

---

## 🛣️ LEKCJA 7.2: Routing i parametry

**Dokumenty:** [Week7-Day3-4-Lesson7.2.md](Week7-Day3-4-Lesson7.2.md)

### Co będziesz robić:
1. Definiować różne typy tras
2. Pracować z path parametrami
3. Pracować z query parametrami
4. Używać wildcard routes
5. Pracować z regex routes

### Główne koncepty:
- Path parametry - :id, :userId
- Query parametry - ?sort=asc&limit=10
- Łączenie path + query
- Wildcard routes - *
- Regex routes - \d+
- Priority routes - specificzne przed generycznym

### Projekty/Ćwiczenia:
- User API routing
- Filtrowanie z query
- Priority routes
- Regex validation
- 3 ćwiczenia

### Czas: **45 minut** (10 teoria + 35 praktyka)

---

## 📨 LEKCJA 7.3: Response handling

**Dokumenty:** [Week7-Day5-6-Lesson7.3.md](Week7-Day5-6-Lesson7.3.md)

### Co będziesz robić:
1. Wysyłać różne typy response
2. Ustawiać status codes
3. Pracować z headers
4. Obsługiwać cookies
5. Implementować redirect i download

### Główne koncepty:
- res.send() - text/HTML
- res.json() - JSON (najczęściej)
- res.status() - HTTP status codes
- res.set() - headers
- res.cookie() - cookies
- res.redirect() - redirect
- Łańcuchowanie methods

### Projekty/Ćwiczenia:
- Różne response metody
- Status codes
- Custom headers
- Cookies
- Warunkowe response
- 3 ćwiczenia

### Czas: **45 minut** (10 teoria + 35 praktyka)

---

## 💎 LEKCJA 7.4: Sesja praktyczna

**Dokumenty:** [Week7-Day7-Lesson7.4.md](Week7-Day7-Lesson7.4.md)

### Co będziesz robić:
1. Budować pełne CRUD API
- Implementować proper error handling
3. Standaryzować responses
4. Testować API w Postmanie
5. Deployować aplikację

### Struktura projektu:
```
express-blog-api/
├── app.js                  (Main)
├── routes/posts.js         (Routing)
├── controllers/
│   └── postController.js   (Logic)
├── models/Post.js          (Data)
├── middleware/
│   └── errorHandler.js     (Errors)
├── utils/response.js       (Helpers)
├── package.json
└── .env
```

### Funkcjonalność:
- CRUD posts (Create, Read, Update, Delete)
- Search i filter
- Statistics endpoint
- Standardized responses
- Error handling
- Professional structure

### Czas: **60 minut** (55 kodowanie + 5 testowanie)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|------|
| 7.1 | [Week7-Day1-2-Lesson7.1.md](Week7-Day1-2-Lesson7.1.md) |
| 7.2 | [Week7-Day3-4-Lesson7.2.md](Week7-Day3-4-Lesson7.2.md) |
| 7.3 | [Week7-Day5-6-Lesson7.3.md](Week7-Day5-6-Lesson7.3.md) |
| 7.4 | [Week7-Day7-Lesson7.4.md](Week7-Day7-Lesson7.4.md) |

---

## ✅ CHECKLIST TYGODNIA 7

### Lekcja 7.1 (Basics):
- [ ] Zainstalowałem Express
- [ ] Stworzył prosty serwer
- [ ] Zrozumiałem HTTP metody
- [ ] Testowałem w Postmanie
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 7.2 (Routing):
- [ ] Pracowałem z path parametrami
- [ ] Pracowałem z query parametrami
- [ ] Testowałem wildcard routes
- [ ] Testowałem regex routes
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 7.3 (Response):
- [ ] Testowałem res.send() i res.json()
- [ ] Ustawiałem status codes
- [ ] Pracowałem z headers
- [ ] Testowałem cookies
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 7.4 (Projekt):
- [ ] Stworzył strukturę projektu
- [ ] Zaimplementowałem CRUD
- [ ] Dodałem error handling
- [ ] Testowałem w Postmanie
- [ ] Stworzył profesjonalny API

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 7 powinieneś umieć:

✅ **Basics:**
- Instalować Express
- Tworzyć serwer HTTP
- Obsługiwać HTTP metody
- Definiować route handlers

✅ **Routing:**
- Tworzyć path parametry
- Pracować z query
- Używać wildcard routes
- Implementować regex validation

✅ **Response:**
- Wysyłać JSON
- Ustawiać status codes
- Pracować z headers
- Obsługiwać cookies

✅ **Praktyka:**
- Pełne CRUD API
- Professional structure
- Error handling
- Testowanie

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "res.send() dwa razy"

```javascript
// ❌ BŁĄD
res.send('first');
res.send('second');  // Błąd!

// ✅ DOBRZE
res.send('only once');
```

### "404 handler na początku"

```javascript
// ❌ BŁĄD
app.use((req, res) => res.status(404).send('Not found'));
app.get('/test', (req, res) => res.send('test'));  // Nigdy nie zadziała!

// ✅ DOBRZE - 404 NA KOŃCU
app.get('/test', (req, res) => res.send('test'));
app.use((req, res) => res.status(404).send('Not found'));
```

### "Middleware zamiast router"

```javascript
// ❌ BŁĄD - Middleware powinny być PRZED routes
app.get('/test', (req, res) => {});
app.use(express.json());  // Za late!

// ✅ DOBRZE
app.use(express.json());  // Najpierw middleware
app.get('/test', (req, res) => {});
```

### "Brakuje JSON parser"

```javascript
// ❌ BŁĄD
app.post('/test', (req, res) => {
  console.log(req.body);  // undefined!
});

// ✅ DOBRZE
app.use(express.json());
app.post('/test', (req, res) => {
  console.log(req.body);  // { ... }
});
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- expressjs.com - Official docs
- mdn.mozilla.org - HTTP basics
- postman.com - API testing tool

### Tutoriale:
- [YouTube] Express.js Tutorial
- [Docs] Express Routing
- [Docs] Express Middleware
- [Article] RESTful API design

### Praktyka:
- Stwórz 3+ różne API
- Eksperymentuj z routing
- Testuj wszystkie endpoints
- Implementuj own middleware

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 7:

**Tydzień 8 czeka!**
- Lekcja 8.1: Middleware zaawansowany
- Lekcja 8.2: Router i modularna struktura
- Lekcja 8.3: Obsługa błędów i plików statycznych
- Lekcja 8.4: Sesja praktyczna

### Przygotowanie:
1. Przejrzyj Express routing
2. Zainstaluj Postman
3. Zaplanuj swój API

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Middleware order matters** - umieść je w logicznym porządku
2. **Specify routes before wildcards** - /users/me przed /users/:id
3. **Always validate input** - nie ufaj req.body
4. **Use consistent responses** - helper classes oszczędzają czas
5. **Test endpoints thoroughly** - Postman jest twoim przyjacielem
6. **Handle errors properly** - nie wpuszczaj błędów na użytkownika
7. **Use environment variables** - PORT, NODE_ENV, itp

---

## 🎉 PODSUMOWANIE

**Tydzień 7 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 12+ ćwiczeń
- ✅ Blog API
- ✅ ~3.5 godziny nauki
- ✅ EXPRESS BASICS OPANOWANY!

Czego się nauczyłeś:
- ✅ Express basics (HTTP, routes)
- ✅ Routing (path, query, wildcard)
- ✅ Response handling (JSON, headers)
- ✅ Praktyka (pełny CRUD API)

**Jesteś gotowy na Tydzień 8 (Middleware)!**

---

**Data:** Tydzień 7 z 20 (35%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 8.1 - Middleware

🚀 **Powodzenia na Tygodniu 8!** 🚀

---

## 📊 HTTP METHODS - PODSUMOWANIE

| Metoda | CRUD | Status | Opis |
|--------|------|--------|------|
| GET | Read | 200 | Pobierz dane |
| POST | Create | 201 | Stwórz nowe |
| PUT | Update | 200 | Zaktualizuj całość |
| PATCH | Update | 200 | Częściowa aktualizacja |
| DELETE | Delete | 204 | Usuń |

---

## 🔗 PROGRESJA NAUKI

```
Tydzień 1: Fundamenty ✅
Tydzień 2: Moduły ✅
Tydzień 3: Promises ✅
Tydzień 4: Async/Await ✅
Tydzień 5: NPM Basics ✅
Tydzień 6: NPM Advanced ✅
Tydzień 7: Express Basics ✅
    ↓
Tydzień 8: Middleware ← NASTĘPNIE
Tydzień 9-10: MongoDB
Tydzień 11-12: Authorization
Tygodnie 13-20: Zaawansowane
```

---

## 🛠️ NARZĘDZIA Z TYGODNIA 7

| Narzędzie | Zastosowanie |
|-----------|--------------|
| Express | Web framework |
| Postman | API testing |
| Nodemon | Auto-restart dev |
| CORS | Cross-origin requests |
| Dotenv | Environment variables |

---

**Gratulacje! Opanowałeś Express.js!** 🎉