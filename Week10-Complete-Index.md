# 📚 TYDZIEŃ 10: KOMPLETNY PRZEWODNIK - ZAAWANSOWANY MONGOOSE

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 10.1 | Walidacja zaawansowana | 50 min | Teoria + Praktyka |
| 3-4 | 10.2 | Relacje i Embedding | 55 min | Praktyka |
| 5-6 | 10.3 | Indeksy i Optymalizacja | 50 min | Praktyka |
| 7 | 10.4 | Sesja praktyczna (Blog API) | 75 min | Projekt |
| **RAZEM** | | | **~3.75 godziny** | |

---

## 📖 LEKCJA 10.1: Walidacja zaawansowana

**Dokumenty:** [Week10-Day1-2-Lesson10.1.md](Week10-Day1-2-Lesson10.1.md)

### Co będziesz robić:
1. Tworzyć built-in walidatory
2. Tworzyć custom validatory
3. Używać pre/post hooks
4. Walidować relacje
5. Obsługiwać błędy

### Główne koncepty:
- Built-in validatory (required, minlength, enum, etc.)
- Custom validators (synchroniczne i asynchroniczne)
- Pre/Post hooks (save, update, remove)
- Hashowanie haseł
- Obsługa błędów walidacji
- Custom error messages

### Projekty/Ćwiczenia:
- User model z walidacją
- Product model z custom validatorem
- Pre-hooks do transformacji
- Post-hooks do logowania
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 🛣️ LEKCJA 10.2: Relacje i Embedding

**Dokumenty:** [Week10-Day3-4-Lesson10.2.md](Week10-Day3-4-Lesson10.2.md)

### Co będziesz robić:
1. Rozumieć embedding vs references
2. Implementować one-to-many
3. Implementować many-to-many
4. Używać populate() zaawansowany
5. Optymalizować queries

### Główne koncepty:
- Embedding (denormalizacja) - zagnieżdżanie
- References (normalizacja) - ID
- One-to-One (1:1)
- One-to-Many (1:n)
- Many-to-Many (n:n)
- populate() - single, nested, multiple
- Virtual populate
- Lean queries

### Projekty/Ćwiczenia:
- Blog model z embedded comments
- User ↔ Posts relacja
- Course ↔ Student (many-to-many)
- Nested populate
- 3 ćwiczenia

### Czas: **55 minut** (10 teoria + 45 praktyka)

---

## 📊 LEKCJA 10.3: Indeksy i Optymalizacja

**Dokumenty:** [Week10-Day5-6-Lesson10.3.md](Week10-Day5-6-Lesson10.3.md)

### Co będziesz robić:
1. Tworzyć indeksy
2. Optymalizować queries
3. Używać select() i lean()
4. Benchmarkować performance
5. Monitorować indeksy

### Główne koncepty:
- Indeksy (single, compound, text, geospatial)
- Query optimization
- select() - wybór pól
- lean() - plain objects
- Benchmarking tools
- Explain plans
- Best practices dla indeksów

### Projekty/Ćwiczenia:
- User model z indeksami
- Query optimization
- Performance benchmark
- Monitoring indeksów
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 💎 LEKCJA 10.4: Sesja praktyczna

**Dokumenty:** [Week10-Day7-Lesson10.4.md](Week10-Day7-Lesson10.4.md)

### Co będziesz robić:
1. Budować production-ready API
2. Łączyć wszystkie koncepty
3. Implementować best practices
4. Error handling zaawansowany
5. Rate limiting i logging

### Struktura projektu:
```
blog-api/
├── models/
│   ├── User.js
│   ├── Post.js
│   └── Comment.js
├── controllers/
│   ├── userController.js
│   ├── postController.js
│   └── commentController.js
├── routes/
│   ├── users.js
│   ├── posts.js
│   └── comments.js
├── middleware/
│   ├── errorHandler.js
│   ├── rateLimit.js
│   └── auth.js
├── app.js
└── server.js
```

### Funkcjonalność:
- Advanced Blog API
- User CRUD + follows
- Post CRUD + likes + comments
- Full-text search
- Pagination & filtering
- Error handling
- Rate limiting
- Optimized queries

### Czas: **75 minut** (60 kodowanie + 15 testing)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|------|
| 10.1 | [Week10-Day1-2-Lesson10.1.md](Week10-Day1-2-Lesson10.1.md) |
| 10.2 | [Week10-Day3-4-Lesson10.2.md](Week10-Day3-4-Lesson10.2.md) |
| 10.3 | [Week10-Day5-6-Lesson10.3.md](Week10-Day5-6-Lesson10.3.md) |
| 10.4 | [Week10-Day7-Lesson10.4.md](Week10-Day7-Lesson10.4.md) |

---

## ✅ CHECKLIST TYGODNIA 10

### Lekcja 10.1 (Walidacja):
- [ ] Rozumiem built-in validatory
- [ ] Stworzył custom validatory
- [ ] Implementowałem pre/post hooks
- [ ] Obsługuję błędy walidacji
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 10.2 (Relacje):
- [ ] Rozumiem embedding vs references
- [ ] Implementowałem one-to-many
- [ ] Implementowałem many-to-many
- [ ] Używam populate()
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 10.3 (Indeksy):
- [ ] Stworzył indeksy
- [ ] Optymalizowałem queries
- [ ] Benchmarkował performance
- [ ] Monitoruję indeksy
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 10.4 (Projekt):
- [ ] Stworzył production-ready API
- [ ] Łączę wszystkie koncepty
- [ ] Implementuję best practices
- [ ] Testowałem w Postmanie
- [ ] Projekt działa!

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 10 powinieneś umieć:

✅ **Walidacja:**
- Built-in i custom validatory
- Pre/post hooks
- Custom error messages
- Hashowanie (bcrypt)

✅ **Relacje:**
- Embedding vs References
- One-to-Many i Many-to-Many
- populate() zaawansowany
- Virtual populate

✅ **Optymalizacja:**
- Indeksy (wszystkie typy)
- Query optimization
- select() i lean()
- Benchmarking i monitoring

✅ **Production:**
- Error handling zaawansowany
- Rate limiting
- Best practices
- Deployment ready

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "Zapomnienie runValidators"

```javascript
// ❌ BŁĄD - walidatory nie sprawdzone
const user = await User.findByIdAndUpdate(id, data);

// ✅ DOBRZE
const user = await User.findByIdAndUpdate(id, data, { runValidators: true });
```

### "Brak ref w referencji"

```javascript
// ❌ BŁĄD
author: mongoose.Schema.Types.ObjectId

// ✅ DOBRZE
author: {
  type: mongoose.Schema.Types.ObjectId,
  ref: 'User'  // WAŻNE!
}
```

### "Too many indekses"

```javascript
// ❌ BŁĄD - każde pole indeksowane
schema.index({ a: 1 });
schema.index({ b: 1 });
schema.index({ c: 1 });

// ✅ DOBRZE - compound
schema.index({ a: 1, b: 1 });
```

### "Zapomnienie lean()"

```javascript
// ❌ SŁABO - full docs
const users = await User.find();

// ✅ DOBRZE - dla read-only
const users = await User.find().lean();
```

### "next() bez parametru w hook"

```javascript
// ❌ BŁĄD - hook się wiesza
schema.pre('save', function() {
  // no next!
});

// ✅ DOBRZE
schema.pre('save', function(next) {
  next();
});
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- mongoosejs.com - Mongoose docs
- docs.mongodb.com - MongoDB
- github.com/dcodeIO/protobuf.js - Serialization

### Tutoriale:
- [YouTube] Mongoose Masterclass
- [Docs] Advanced Mongoose Features
- [Article] MongoDB Indexing Best Practices
- [Guide] Mongoose Validation

### Praktyka:
- Stwórz 5+ modelów
- Implementuj różne walidatory
- Eksperymentuj z relacjami
- Benchmark queries
- Optymalizuj API

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 10:

**Tydzień 11 czeka!**
- Lekcja 11.1: JWT Authentication
- Lekcja 11.2: Refresh tokens
- Lekcja 11.3: Role-based access
- Lekcja 11.4: Sesja praktyczna

### Przygotowanie:
1. Review JWT concepts
2. Zainstaluj jsonwebtoken
3. Zaplanuj auth architecture

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Waliduj zawsze** - schema level + application level
2. **Indexuj mądrze** - tylko najczęstsze queries
3. **Populate ostrożnie** - N+1 problem
4. **lean() dla read** - faster plain objects
5. **Optimize early** - nie czekaj aż będzie za wolno
6. **Monitor production** - track indexes + slow queries
7. **Benchmark regularly** - know your baselines

---

## 🎉 PODSUMOWANIE

**Tydzień 10 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 12+ ćwiczeń
- ✅ Advanced Blog API
- ✅ ~3.75 godziny nauki
- ✅ ZAAWANSOWANY MONGOOSE!

Czego się nauczyłeś:
- ✅ Walidacja zaawansowana
- ✅ Relacje między dokumentami
- ✅ Optymalizacja queries
- ✅ Indeksy i performance
- ✅ Production-ready API

**Jesteś gotowy na Tydzień 11 (Autentykacja)!**

---

**Data:** Tydzień 10 z 20 (50%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 11.1 - JWT Authentication

🚀 **Powodzenia na Tygodniu 11!** 🚀

---

## 📊 MONGOOSE CHECKLIST

| Koncepcja | Zrozumiał? | Implementował? |
|-----------|-----------|----------------|
| Schemas | ✅ | ✅ |
| Models | ✅ | ✅ |
| Validation | ✅ | ✅ |
| Hooks | ✅ | ✅ |
| Relationships | ✅ | ✅ |
| populate() | ✅ | ✅ |
| Indexes | ✅ | ✅ |
| Optimization | ✅ | ✅ |

---

## 🛠️ NARZĘDZIA Z TYGODNIA 10

| Narzędzie | Zastosowanie |
|-----------|--------------|
| Built-in validators | Walidacja pól |
| Custom validators | Logika biznesowa |
| Pre/Post hooks | Middleware |
| Indexes | Performance |
| populate() | Relacje |
| lean() | Optymalizacja |
| explain() | Query analysis |
| aggregate() | Advanced queries |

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
Tydzień 8: Express Advanced ✅
Tydzień 9: MongoDB & Mongoose ✅
Tydzień 10: Advanced Mongoose ✅
    ↓
Tydzień 11: Autoryzacja (JWT) ← NASTĘPNIE
Tydzień 12: Testing
Tygodnie 13-20: Zaawansowane
```

---

**Gratulacje! Jesteś ekspertem od Mongoose!** 🎉