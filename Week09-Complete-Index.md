# 📚 TYDZIEŃ 9: KOMPLETNY PRZEWODNIK - MONGODB I MONGOOSE

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 9.1 | MongoDB - Podstawy | 45 min | Teoria + Praktyka |
| 3-4 | 9.2 | Mongoose - Modele i Schematy | 50 min | Praktyka |
| 5-6 | 9.3 | CRUD z Mongoose | 50 min | Praktyka |
| 7 | 9.4 | Sesja praktyczna (Blog API) | 70 min | Projekt |
| **RAZEM** | | | **~3.75 godziny** | |

---

## 📖 LEKCJA 9.1: MongoDB - Podstawy

**Dokumenty:** [Week09-Day1-2-Lesson9.1.md](Week09-Day1-2-Lesson9.1.md)

### Co będziesz robić:
1. Tworzyć konto MongoDB Atlas
2. Łączyć się z bazą
3. Wykonywać CRUD operacje
4. Pracować z Collections
5. Filtrować dokumenty

### Główne koncepty:
- Bazy dokumentowe vs relacyjne
- MongoDB Atlas (cloud)
- Collections i Documents
- CRUD (Create, Read, Update, Delete)
- Operatory MongoDB ($gt, $lt, $in)
- Connection string i .env

### Projekty/Ćwiczenia:
- Setup Atlas
- CRUD aplikacja
- Filtry i query
- Operacje batch
- 3 ćwiczenia

### Czas: **45 minut** (10 teoria + 35 praktyka)

---

## 🛣️ LEKCJA 9.2: Mongoose - Modele i Schematy

**Dokumenty:** [Week09-Day3-4-Lesson9.2.md](Week09-Day3-4-Lesson9.2.md)

### Co będziesz robić:
1. Instalować Mongoose
2. Definiować Schematy
3. Tworzyć Modele
4. Dodawać walidację
5. Implementować middleware

### Główne koncepty:
- MongoDB driver vs Mongoose ORM
- Schemy (definicja struktury)
- Modele (fabryka dokumentów)
- SchemaTypes (String, Number, Date, etc.)
- Walidacja (required, unique, min/max)
- Pre/Post hooks (middleware)
- Custom methods (instance i static)

### Projekty/Ćwiczenia:
- Model User
- Model Product
- Walidacja danych
- Hooks i middleware
- Custom methods
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 📨 LEKCJA 9.3: CRUD z Mongoose

**Dokumenty:** [Week09-Day5-6-Lesson9.3.md](Week09-Day5-6-Lesson9.3.md) 

### Co będziesz robić:
1. Tworzyć REST API
2. Implementować CRUD
3. Obsługiwać błędy
4. Walidować dane
5. Testować endpoint

### Główne koncepty:
- REST API architecture
- CRUD operacje (Create, Read, Update, Delete)
- Error handling (ValidationError, duplicate key)
- Mongoose operacje (find, findById, create, update)
- Filtry i search
- Pagination i sorting
- Express controllers

### Projekty/Ćwiczenia:
- User API
- Product API
- Search endpoint
- Error handling
- Validation
- 3 ćwiczenia

### Czas: **50 minut** (10 teoria + 40 praktyka)

---

## 💎 LEKCJA 9.4: Sesja praktyczna

**Dokumenty:** [Week09-Day7-Lesson9.4.md](Week09-Day7-Lesson9.4.md)

### Co będziesz robić:
1. Tworzyć relacje (references)
2. Używać populate()
3. Budować Blog API
4. Implementować Comments
5. Testować pełny projekt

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
├── app.js
└── db.js
```

### Funkcjonalność:
- User CRUD
- Post CRUD (z referencją do User)
- Comment CRUD (z referencjami do User i Post)
- Nested population
- Dwukierunkowe relacje
- Validation

### Czas: **70 minut** (60 kodowanie + 10 testowanie)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|------|
| 9.1 | [Week09-Day1-2-Lesson9.1.md](Week09-Day1-2-Lesson9.1.md) |
| 9.2 | [Week09-Day3-4-Lesson9.2.md](Week09-Day3-4-Lesson9.2.md) |
| 9.3 | [Week09-Day5-6-Lesson9.3.md](Week09-Day5-6-Lesson9.3.md) |
| 9.4 | [Week09-Day7-Lesson9.4.md](Week09-Day7-Lesson9.4.md) |

---

## ✅ CHECKLIST TYGODNIA 9

### Lekcja 9.1 (MongoDB):
- [ ] Stworzył konto Atlas
- [ ] Podłączył się do bazy
- [ ] Testował CRUD operacje
- [ ] Pracował z Collections
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 9.2 (Mongoose):
- [ ] Zainstalowałem Mongoose
- [ ] Stworzył Schema i Model
- [ ] Dodał walidację
- [ ] Implementowałem hooks
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 9.3 (REST API):
- [ ] Stworzył REST API
- [ ] Implementowałem CRUD
- [ ] Obsłużył błędy
- [ ] Walidowałem dane
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 9.4 (Projekt):
- [ ] Stworzył relacje
- [ ] Używam populate()
- [ ] Stworzył Blog API
- [ ] Testowałem w Postmanie
- [ ] Projekt działa!

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 9 powinieneś umieć:

✅ **MongoDB:**
- Tworzyć konto Atlas
- Pracować z Collections/Documents
- Wykonywać CRUD
- Filtrować i sortować

✅ **Mongoose:**
- Definować Schematy
- Tworzyć Modele
- Walidować dane
- Dodawać middleware

✅ **REST API:**
- Budować endpoints
- Implementować CRUD
- Obsługiwać błędy
- Walidować input

✅ **Relacje:**
- References vs Embedding
- populate()
- Zagnieżdżone querki
- Dwukierunkowe relacje

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "Connection string error"

```javascript
// ❌ BŁĄD - brakuje hasła
mongodb+srv://admin:@cluster...

// ✅ DOBRZE - hasło wstawione
mongodb+srv://admin:PASSWORD@cluster...
```

### "Zapomnienie await"

```javascript
// ❌ BŁĄD
const user = User.findById(id);  // Promise!

// ✅ DOBRZE
const user = await User.findById(id);
```

### "Brakuje populate"

```javascript
// ❌ BŁĄD - zwraca tylko ObjectId
const post = await Post.findById(id);
console.log(post.author);  // ObjectId("...")

// ✅ DOBRZE
const post = await Post.findById(id).populate('author');
console.log(post.author);  // { _id: "...", name: "John", ... }
```

### "new: true zapomniany"

```javascript
// ❌ BŁĄD - zwraca stary dokument
const user = await User.findByIdAndUpdate(id, data);

// ✅ DOBRZE
const user = await User.findByIdAndUpdate(id, data, { new: true });
```

### "Duplicate key error"

```javascript
// ❌ BŁĄD - email już istnieje
const user = await User.create({ email: 'john@example.com' });

// ✅ DOBRZE - obsługuj błąd
try {
  await User.create({ email });
} catch (err) {
  if (err.code === 11000) {
    return res.status(400).json({ error: 'Email exists' });
  }
}
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- mongodb.com/docs - Official MongoDB
- mongoosejs.com - Mongoose
- mongodb.com/cloud/atlas - MongoDB Atlas

### Tutoriale:
- [YouTube] MongoDB Full Course
- [Docs] Mongoose Validation
- [Article] MongoDB Best Practices
- [Guide] Mongoose Population

### Praktyka:
- Stwórz co najmniej 3 modele
- Implementuj różne typu walidacji
- Eksperymentuj z relacjami
- Optymalizuj queries

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 9:

**Tydzień 10 czeka!**
- Lekcja 10.1: Walidacja zaawansowana
- Lekcja 10.2: Relacje i embedding
- Lekcja 10.3: Indeksy i optymalizacja
- Lekcja 10.4: Sesja praktyczna

### Przygotowanie:
1. Przejrzyj Mongoose docs
2. Przygotuj 3 modele
3. Zaplanuj relacje

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Zawsze await** - nie zapomnij await na operacjach async
2. **Error handling** - obsługuj ValidationError i duplicate keys
3. **Populate smartly** - zbyt wiele populate spowalnia
4. **Indeksy** - indeksuj pola które czesto filtrowanych
5. **Validation matters** - waliduj na poziomie schema
6. **Pre-hooks useful** - hashuj hasła w pre('save')
7. **Split controllers** - nie mieszaj logiki w routes

---

## 🎉 PODSUMOWANIE

**Tydzień 9 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 12+ ćwiczeń
- ✅ Blog API z relacjami
- ✅ ~3.75 godziny nauki
- ✅ MONGODB OPANOWANY!

Czego się nauczyłeś:
- ✅ MongoDB Atlas (cloud database)
- ✅ Collections i Documents
- ✅ Mongoose ORM/ODM
- ✅ Schematy i Walidacja
- ✅ CRUD operacje
- ✅ Relacje i populate()

**Jesteś gotowy na Tydzień 10 (Zaawansowana walidacja)!**

---

**Data:** Tydzień 9 z 20 (45%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 10.1 - Walidacja zaawansowana

🚀 **Powodzenia na Tygodniu 10!** 🚀

---

## 📊 MONGODB vs SQL

| MongoDB | SQL |
|---------|-----|
| Collection | Table |
| Document | Row |
| Field | Column |
| _id | PRIMARY KEY |
| Flexible schema | Fixed schema |
| Denormalization | Normalization |
| NoSQL | SQL |
| JSON-like | Structured tables |

---

## 🛠️ NARZĘDZIA Z TYGODNIA 9

| Narzędzie | Zastosowanie |
|-----------|--------------|
| MongoDB Atlas | Cloud database |
| Mongoose | ORM/ODM |
| MongoDB Compass | GUI client |
| Postman | API testing |
| .env | Configuration |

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
    ↓
Tydzień 10: Zaawansowana walidacja ← NASTĘPNIE
Tydzień 11-12: Autoryzacja & JWT
Tygodnie 13-20: Zaawansowane
```

---

**Gratulacje! Opanowałeś MongoDB i Mongoose!** 🎉