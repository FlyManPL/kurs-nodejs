# 📚 TYDZIEŃ 3: KOMPLETNY PRZEWODNIK - ASYNCHRONICZNOŚĆ

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 3.1 | Event Loop i Non-blocking I/O | 40 min | Teoria + Praktyka |
| 3-4 | 3.2 | Callbacki i Callback Hell | 40 min | Praktyka |
| 5-6 | 3.3 | Promisy | 45 min | Praktyka |
| 7 | 3.4 | Sesja Praktyczna | 60 min | Projekt |
| **RAZEM** | | | **~3.5 godziny** | |

---

## 📖 LEKCJA 3.1: Event Loop i Non-blocking I/O

**Dokumenty:** [Week3-Day1-2-Lesson3.1.md](Week3-Day1-2-Lesson3.1.md)

### Co będziesz robić:
1. Zrozumieć jak działa Event Loop
2. Uczyć się różnicy: blokujący vs nieblokujący kod
3. Poznać fazy Event Loop
4. Rozróżnić Microtasks od Macrotasks
5. Debugować asynchroniczne problemy

### Główne koncepty:
- Event Loop - nieskończona pętla obsługująca zdarzenia
- 6 faz Event Loop (Timers, I/O, Poll, Check, Close)
- Synchroniczny kod vs Asynchroniczny
- setTimeout, Promise, fs.readFile - różne czasy

### Projekty/Ćwiczenia:
- Blokujący vs nieblokujący kod (demo)
- Event Loop fazy (5 programów)
- FS operacje w Event Loop
- 3 ćwiczenia do przewidzenia kolejności

### Czas: **40 minut** (15 teoria + 25 praktyka)

---

## 🔄 LEKCJA 3.2: Callbacki i Callback Hell

**Dokumenty:** [Week3-Day3-4-Lesson3.2.md](Week3-Day3-4-Lesson3.2.md)

### Co będziesz robić:
1. Definiować callback functions
2. Pracować z asynchronicznym kodem
3. Rozpoznawać "Callback Hell" (zagnieżdzenie)
4. Stosować named functions jako rozwiązanie

### Główne koncepty:
- Callback = funkcja jako argument
- Callback Hell = trudne do czytania zagnieżdzenie
- Rozwiązanie 1: Named Functions
- Rozwiązanie 2: Promisy (następna lekcja)

### Projekty/Ćwiczenia:
- Callback basic example
- Callback Hell demo
- Rozwiązanie z named functions
- Error-First Convention

### Czas: **40 minut** (10 teoria + 30 praktyka)

---

## 🤝 LEKCJA 3.3: Promisy

**Dokumenty:** [Week3-Day5-6-Lesson3.3.md](Week3-Day5-6-Lesson3.3.md)

### Co będziesz robić:
1. Tworzyć Promisy
2. Używać `.then()`, `.catch()`, `.finally()`
3. Łańcuchować Promisy
4. Pracować z `Promise.all()` i `Promise.race()`

### Główne koncepty:
- Promise - obietnica przyszłego wyniku
- 3 stany: Pending, Fulfilled, Rejected
- `.then(success)` → `.catch(error)` → `.finally(cleanup)`
- Łańcuchowanie (chaining)
- Promise.all() - czeka na wszystkie
- Promise.race() - zwraca pierwszą

### Projekty/Ćwiczenia:
- Promise basic example
- Promise chaining (3 kroki)
- Promise.all() - równoległa obsługa
- Promise.race() - wyścig
- Promisify FS
- 6 programów + ćwiczenia

### Czas: **45 minut** (15 teoria + 30 praktyka)

---

## 🚀 LEKCJA 3.4: Sesja Praktyczna

**Dokumenty:** [Week3-Day7-Lesson3.4.md](Week3-Day7-Lesson3.4.md)

### Co będziesz robić:
1. Konwertować callback kod na Promisy
2. Budować skomplikowane łańcuchy asynchroniczne
3. Obsługiwać błędy w Promise
4. Pracować z rzeczywistymi operacjami na plikach

### Struktura projektu:
```
async-mastery/
├── lib/
│   ├── fileHelper.js    (Promisified FS)
│   └── logger.js        (Logger Helper)
├── data/                (Dane testowe)
├── output/              (Wyniki)
└── app.js               (5 scenariuszy)
```

### Funkcjonalność:
- SCENARIO 1: Sekwencyjna obsługa
- SCENARIO 2: Równoległa obsługa (Promise.all)
- SCENARIO 3: Transformacja danych
- SCENARIO 4: Łańcuchowanie operacji
- SCENARIO 5: Kombinacja (zaawansowana)

### Czas: **60 minut** (50 kodowanie + 10 testowanie)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|----|
| 3.1 | [Week3-Day1-2-Lesson3.1.md](Week3-Day1-2-Lesson3.1.md) |
| 3.2 | [Week3-Day3-4-Lesson3.2.md](Week3-Day3-4-Lesson3.2.md) |
| 3.3 | [Week3-Day5-6-Lesson3.3.md](Week3-Day5-6-Lesson3.3.md) |
| 3.4 | [Week3-Day7-Lesson3.4.md](Week3-Day7-Lesson3.4.md) |

---

## ✅ CHECKLIST TYGODNIA 3

### Lekcja 3.1 (Event Loop):
- [ ] Przeczytałem teorię Event Loop
- [ ] Uruchomiłem 5 demo programów
- [ ] Zrozumiałem fazy Event Loop
- [ ] Rozróżniam Microtasks od Macrotasks
- [ ] Zrobiłem 3 ćwiczenia o kolejności

### Lekcja 3.2 (Callbacki):
- [ ] Stworzyłem callback function
- [ ] Zrozumiałem Callback Hell
- [ ] Refaktoryzowałem kod na named functions
- [ ] Poznałem Error-First Convention
- [ ] Przetestowałem wszystko

### Lekcja 3.3 (Promisy):
- [ ] Stworzył Promise od zera
- [ ] Użyłem .then(), .catch(), .finally()
- [ ] Łańcuchowałem 3+ Promisy
- [ ] Testowałem Promise.all() i Promise.race()
- [ ] Promisified FS operacje
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 3.4 (Projekt):
- [ ] Zamieniłem callbacks na Promisy
- [ ] Stworzył File Operations Master
- [ ] Leczyłem wiele plików równolegle
- [ ] Obsługę błędy poprawnie
- [ ] Testowałem 5 scenariuszy
- [ ] Uruchomiłem pełny app.js

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 3 powinieneś umieć:

✅ **Event Loop:**
- Jak Node.js obsługuje asynchroniczność
- 6 faz pętli (Timers, I/O, Poll, Check, Close)
- Dlaczego setTimeout nie jest dokładny
- Kiedy microtasks wykonują się vs macrotasks

✅ **Callbacki:**
- Definiować callback functions
- Rozpoznawać i unikać Callback Hell
- Stosować named functions
- Pracować z asynchronicznym API

✅ **Promisy:**
- Tworzyć Promise z resolve/reject
- Łańcuchować operacje .then().then().then()
- Obsługiwać błędy .catch()
- Czyścić zasoby .finally()
- Czekać na wszystkie Promise.all()
- Wyścig Promise.race()

✅ **Praktyka:**
- Konwertować callback kod
- Budować kompleksowe łańcuchy
- Pracować z rzeczywistymi FS operacjami
- Debugować problemy asynchroniczne

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "Promise nie czeka na console.log"

```javascript
// ❌ BŁĄD
myPromise.then(r => console.log(r));
console.log('Koniec');  // Wyświetli się PRZED!

// ✅ DOBRZE
myPromise
  .then(r => {
    console.log(r);
    console.log('Koniec');  // Tutaj jest OK
  });
```

### "Brak return w .then()"

```javascript
// ❌ BŁĄD
promise
  .then(r => doSomething(r))  // Brak return!
  .then(r2 => console.log(r2)); // r2 jest undefined

// ✅ DOBRZE
promise
  .then(r => {
    return doSomething(r);  // Return!
  })
  .then(r2 => console.log(r2));
```

### "setTimeout([ms]) jest dokładny"

```javascript
// ❌ BŁĄD
setTimeout(() => {}, 1000);  // Dokładnie 1s? NIE!

// ✅ DOBRZE
setTimeout(() => {}, 1000);  // MINIMUM 1s, może być drużej
```

### "Unhandled Promise rejection"

```javascript
// ❌ BŁĄD
promise.then(r => processData(r));
// Jeśli error - niełapany!

// ✅ DOBRZE
promise
  .then(r => processData(r))
  .catch(err => console.error(err));
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- nodejs.org/api/process.html - Process API
- developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
- javascript.info/promise-basics
- javascript.info/microtask-queue

### Tutoriale:
- [YouTube] Event Loop - Philip Roberts (KLASYK!)
- [YouTube] Promises - Web Dev Simplified
- [Article] Understanding the Event Loop - Digital Ocean

### Praktyka:
- JavaScript Promises kata (Codewars)
- Praktykuj .then()/.catch() na simple API
- Stwórz własny Promisify helper

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 3:

**Tydzień 4 czeka na Ciebie!**
- Lekcja 4.1: Async/Await (najłatwiejsze!)
- Lekcja 4.2: Obsługa błędów i edge cases
- Lekcja 4.3: Zaawansowane techniki
- Lekcja 4.4: Sesja praktyczna

### Przygotowanie:
1. Przejrzyj dokumentację async/await
2. Pamiętaj: async/await to tylko "sugar" nad Promises!
3. Będzie dużo łatwiej czytać kod

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Promises to fundacja** - async/await jest na nich zbudowany
2. **Error handling jest kluczowy** - zawsze używaj .catch()
3. **Debugowanie z console.log** - dodaj wszędzie aby śledzić kod
4. **Promise.all() jest szybkie** - gdy operacje są niezależne
5. **Unikaj zagnieżdzenia** - zawsze łańcuchuj
6. **Event Loop jest WSZĘDZIE** - zrozumienie go to supermoc!

---

## 🎉 PODSUMOWANIE

**Tydzień 3 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 14+ programów
- ✅ 10+ ćwiczeń praktycznych
- ✅ ~3.5 godziny nauki
- ✅ Asynchroniczność OPANOWANA

Czego się nauczyłeś:
- ✅ Event Loop (serce Node.js)
- ✅ Callbacki (i jak ich unikać)
- ✅ Promisy (narzędzie do asynchroniczności)
- ✅ Praktyka (rzeczywiste operacje)

**Jesteś gotowy na Tydzień 4 (Async/Await)!**

---

**Data:** Tydzień 3 z 20 (15%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 4.1 - Async/Await

🚀 **Powodzenia na Tygodniu 4!** 🚀

---

## 📊 PORÓWNANIE TYGODNI

| Aspekt | Tydzień 1 | Tydzień 2 | Tydzień 3 |
|--------|-----------|----------|----------|
| **Fokus** | Fundamenty | Moduły | Asynchroniczność |
| **Główne tematy** | Architektura, moduły | FS, Path, HTTP, Events | Event Loop, Callbacks, Promises |
| **Projekty** | 3 | 4 | 8 |
| **Czas** | ~3-4h | ~3h | ~3.5h |
| **Trudność** | ⭐ Łatwy | ⭐⭐ Średni | ⭐⭐ Średni |

---

## 🔗 PROGRESJA NAUKI

```
Tydzień 1: Fundamenty ✅
    ↓
Tydzień 2: Moduły wbudowane ✅
    ↓
Tydzień 3: Asynchroniczność ✅
    ↓
Tydzień 4: Async/Await ← NASTĘPNIE
    ↓
Tygodnie 5-20: NPM, Express, MongoDB, Docker, Projekt
```

---

**Gratulacje! Opanowałeś asynchroniczność Node.js!** 🎉