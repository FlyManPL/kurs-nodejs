# 📚 TYDZIEŃ 2: KOMPLETNY PRZEWODNIK - WSZYSTKIE LEKCJE

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 2.1 | Moduł FS (File System) | 45 min | Praktyka |
| 3-4 | 2.2 | Moduł Path i OS | 45 min | Praktyka |
| 5-6 | 2.3 | Moduł HTTP i Events | 50 min | Praktyka |
| 7 | 2.4 | Projekt - Blog API | 60 min | Projekt |
| **RAZEM** | | | **~3 godziny** | |

---

## 📖 LEKCJA 2.1: Moduł FS (File System)

**Dokumenty:** [Week2-Day1-2-Lesson2.1.md](Week2-Day1-2-Lesson2.1.md)

### Co będziesz robić:
1. Czytać pliki (sync i async)
2. Pisać do plików
3. Dopisywać zawartość
4. Pracować z katalogami
5. Kopiować, usuwać, przenosić pliki

### Główne funkcje:
- `fs.readFile()` - czytaj asynchronicznie
- `fs.readFileSync()` - czytaj synchronicznie
- `fs.writeFile()` - pisz do pliku
- `fs.appendFile()` - dopisz do pliku
- `fs.mkdir()`, `fs.readdir()` - katalogi
- `fs.copyFile()`, `fs.unlink()` - operacje

### Projekty:
- Logger aplikacji (6 programów)
- Moduł Logger (class)

### Czas: **45 minut**

---

## 🖥️ LEKCJA 2.2: Moduł Path i OS

**Dokumenty:** [Week2-Day3-4-Lesson2.2.md](Week2-Day3-4-Lesson2.2.md)

### Co będziesz robić:
1. Pracować ze ścieżkami bezpiecznie
2. Obsługiwać ścieżki (Windows/Linux)
3. Pobierać informacje systemowe
4. Monitorować zasoby

### Główne funkcje Path:
- `path.join()` - łącz ścieżki
- `path.resolve()` - pełna ścieżka
- `path.basename()` - nazwa pliku
- `path.dirname()` - katalog
- `path.extname()` - rozszerzenie
- `path.parse()` - rozbij ścieżkę
- `path.sep` - separator systemu

### Główne funkcje OS:
- `os.platform()` - system operacyjny
- `os.arch()` - architektura
- `os.cpus()` - procesory
- `os.totalmem()` - całkowita RAM
- `os.freemem()` - wolna RAM
- `os.uptime()` - czas pracy
- `os.userInfo()` - informacje użytkownika

### Projekty:
- System Info Dashboard
- File Organizer

### Czas: **45 minut**

---

## 🚀 LEKCJA 2.3: Moduł HTTP i Events

**Dokumenty:** [Week2-Day5-6-Lesson2.3.md](Week2-Day5-6-Lesson2.3.md)

### Co będziesz robić:
1. Tworzyć HTTP serwer
2. Obsługiwać żądania i odpowiedzi
3. Pracować z EventEmitter
4. Tworzyć własne zdarzenia
5. Budować TODO serwer z interfejsem

### Główne koncepty:
- HTTP metody: GET, POST, PUT, DELETE
- Request/Response obiekty
- Status kody: 200, 201, 404, 500
- EventEmitter - system zdarzeń
- Custom events

### Projekty:
- Najprostszy serwer (1 linii)
- Routing żądań
- Query parametry
- Custom Event Emitter
- TODO API z HTML frontend

### Czas: **50 minut**

---

## 🔧 LEKCJA 2.4: Sesja Praktyczna - Blog API

**Dokumenty:** [Week2-Day7-Lesson2.4.md](Week2-Day7-Lesson2.4.md)

### Co będziesz robić:
1. Integrować wszystkie moduły
2. Budować pełny CRUD API
3. Pracować z JSON bazą danych
4. Logować operacje
5. Testować API z curl

### Struktura projektu:
```
blog-api/
├── data/
│   ├── posts.json
│   └── comments.json
├── modules/
│   ├── database.js     (FS + JSON)
│   ├── logger.js       (Events)
│   └── api.js          (HTTP)
├── logs/               (FS logs)
└── app.js              (main)
```

### CRUD Operacje:
- GET /api/posts
- GET /api/posts/:id
- POST /api/posts
- PUT /api/posts/:id
- DELETE /api/posts/:id
- GET /api/comments
- POST /api/comments
- GET /api/status

### Funkcjonalność:
- Logger z Events
- Database z FS
- API z HTTP
- JSON storage
- Error handling

### Czas: **60 minut**

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|----|
| 2.1 | [Week2-Day1-2-Lesson2.1.md](Week2-Day1-2-Lesson2.1.md) |
| 2.2 | [Week2-Day3-4-Lesson2.2.md](Week2-Day3-4-Lesson2.2.md) |
| 2.3 | [Week2-Day5-6-Lesson2.3.md](Week2-Day5-6-Lesson2.3.md) |
| 2.4 | [Week2-Day7-Lesson2.4.md](Week2-Day7-Lesson2.4.md) |

---

## ✅ CHECKLIST TYGODNIA 2

### Lekcja 2.1 (FS):
- [ ] Przeczytałem 6 programów do czytania/pisania
- [ ] Stworzył Logger moduł (class)
- [ ] Stworzył aplikację TODO z zapisem do JSON
- [ ] Przetestowałem wszystko
- [ ] Zrozumiałem sync vs async

### Lekcja 2.2 (Path + OS):
- [ ] Przeczytałem 4 demo programy
- [ ] Stworzył System Info Dashboard
- [ ] Uruchomiłem na moim komputerze
- [ ] Nauczyłem się ścieżek niezależnie od systemu
- [ ] Zrozumiałem OS functions

### Lekcja 2.3 (HTTP + Events):
- [ ] Stworzył 6 serwerów HTTP
- [ ] Zrozumiałem EventEmitter
- [ ] Stworzył Custom Events
- [ ] Stworzył TODO serwer z HTML
- [ ] Testowałem w przeglądarce

### Lekcja 2.4 (Projekt):
- [ ] Stworzył strukturę blog-api
- [ ] Stworzył modules (logger, database, api)
- [ ] Stworzył app.js
- [ ] Testowałem wszystkie endpoints
- [ ] Zapisałem dane do JSON
- [ ] Logowałem operacje

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 2 powinieneś umieć:

✅ **FS Moduł:**
- Czytać i pisać pliki
- Pracować z katalogami
- Obsługiwać błędy FS
- Tworzyć loggers
- Pracować z JSON

✅ **Path + OS Moduły:**
- Tworzyć ścieżki przenośne
- Pracować ze ścieżkami
- Pobierać info systemowe
- Monitorować zasoby
- Pisać kod dla każdego OS

✅ **HTTP + Events:**
- Tworzyć serwery HTTP
- Obsługiwać żądania
- Zwracać JSON
- Pracować z EventEmitter
- Tworzyć custom zdarzenia
- Budować interaktywne aplikacje

✅ **Integracja:**
- Łączyć moduły razem
- Budować pełny CRUD API
- Testować API
- Logować operacje
- Pracować z JSON bazą

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "ENOENT: no such file"
```javascript
// Zawsze sprawdzaj błąd!
fs.readFile('plik.txt', (err, data) => {
  if (err) {
    console.error('Plik nie znaleziony');
    return;
  }
  console.log(data);
});
```

### "Port already in use"
```bash
# Użyj inny port
node app.js  # Port 3000 zajęty?
# Zmień na 3001, 3002, itd.
```

### "Can't find module"
```javascript
// Zawsze używaj ./
const db = require('./modules/database.js');
// Nie: require('modules/database.js')
```

### "Callback Hell"
```javascript
// ❌ ZAŁO
fs.readFile('1.txt', (err, d1) => {
  fs.readFile('2.txt', (err, d2) => {
    fs.readFile('3.txt', (err, d3) => {
      // Zaokopany!
    });
  });
});

// ✅ DROGI BOŻ - będzie w Tygodniu 3 (Promises)
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- nodejs.org/api/fs.html
- nodejs.org/api/path.html
- nodejs.org/api/os.html
- nodejs.org/api/http.html
- nodejs.org/api/events.html

### Tutoriale:
- [YouTube] Learn Node.js - freeCodeCamp
- [YouTube] Node.js Tutorial - Traversy Media

### Praktyka:
- Stwórz swój Logger
- Stwórz System Monitor
- Stwórz File Manager API
- Stwórz Chat Server (zaawansowane)

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 2:

**Tydzień 3 czeka na Ciebie!**
- Lekcja 3.1: Event Loop
- Lekcja 3.2: Callbacki
- Lekcja 3.3: Promises
- Lekcja 3.4: Sesja praktyczna

### Przygotowanie:
1. Przejrzyj dokumentację Promises
2. Przygotuj folder dla nowych projektów
3. Zainstaluj Postman (testowanie API)
4. Przeczytaj rekomendacje na następną lekcję

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Event Loop będzie trudny** - czytaj powoli
2. **Callbacks → Promises** - to naturalna progresja
3. **Async/Await jest najłatwiejsze** - czekaj na to!
4. **Promises są wszędzie** - warto je opanować
5. **Testy są ważne** - Postman to Twój przyjaciel

---

## 🎉 PODSUMOWANIE

**Tydzień 2 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 4 projekty
- ✅ 20+ programów do skopiowania
- ✅ ~3 godziny nauki
- ✅ Wbudowane moduły Node.js

Czego się nauczyłeś:
- ✅ FS (pracy z plikami)
- ✅ Path + OS (informacje systemowe)
- ✅ HTTP (serwery)
- ✅ Events (zdarzenia)
- ✅ Integracja (CRUD API)

**Jesteś gotowy na Tydzień 3 (Asynchroniczność)!**

---

**Data:** Tydzień 2 z 20 (10%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 3.1 - Event Loop

🚀 **Powodzenia na Tygodniu 3!** 🚀

---

## 📊 PORÓWNANIE TYGODNI

| Aspekt | Tydzień 1 | Tydzień 2 |
|--------|-----------|----------|
| **Fokus** | Fundamenty | Moduły |
| **Główne tematy** | Architektura, moduły | FS, Path, HTTP, Events |
| **Projekty** | 3 (Hello, Kalkulator, Manager) | 4 (Logger, SysInfo, TODO, Blog API) |
| **Czas** | ~3-4h | ~3h |
| **Trudność** | ⭐ Łatwy | ⭐⭐ Średni |

---

## 🔗 LINKI DO PEŁNEGO KURSU

- Tydzień 1: Fundamenty ✅
- Tydzień 2: Moduły wbudowane ✅
- Tydzień 3: Asynchroniczność → Wkrótce!
- Tydzień 4-20: Zaawansowane → Wkrótce!