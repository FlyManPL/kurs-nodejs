# 📚 TYDZIEŃ 4: KOMPLETNY PRZEWODNIK - ASYNC/AWAIT

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 4.1 | Async/Await Basics | 40 min | Teoria + Praktyka |
| 3-4 | 4.2 | Obsługa błędów i edge cases | 45 min | Praktyka |
| 5-6 | 4.3 | Zaawansowane techniki | 50 min | Praktyka |
| 7 | 4.4 | Sesja Praktyczna | 60 min | Projekt |
| **RAZEM** | | | **~3.5 godziny** | |

---

## 📖 LEKCJA 4.1: Async/Await Basics

**Dokumenty:** [Week4-Day1-2-Lesson4.1.md](Week4-Day1-2-Lesson4.1.md)

### Co będziesz robić:
1. Tworzyć `async` funkcje
2. Używać `await` do czekania na Promise
3. Obsługiwać błędy z `try/catch`
4. Porównywać async/await z Promise'ami
5. Pisać czysty asynchroniczny kod

### Główne koncepty:
- Async - zwraca ZAWSZE Promise
- Await - czeka na Promise (tylko w async)
- Try/catch - obsługa błędów
- Finally - cleanup
- Sekwencyjna vs równoległa

### Projekty/Ćwiczenia:
- Async function basics (2 programy)
- Await vs bez await
- Try/catch demo
- Async vs Promise porównanie
- Sekwencyjna vs równoległa
- 3 ćwiczenia

### Czas: **40 minut** (10 teoria + 30 praktyka)

---

## 🔄 LEKCJA 4.2: Obsługa błędów i edge cases

**Dokumenty:** [Week4-Day3-4-Lesson4.2.md](Week4-Day3-4-Lesson4.2.md)

### Co będziesz robić:
1. Używać try/catch w pętlach
2. Obsługiwać finally w async
3. Implementować timeouty
4. Unikać race conditions
5. Pisać bezpieczny kod

### Główne koncepty:
- Try/catch w pętlach - każda iteracja osobnie
- Finally - ZAWSZE się wykonuje
- Promise.race() - timeout
- Race condition - flaga do śledzenia
- Bezpieczna asynchroniczność

### Projekty/Ćwiczenia:
- Try/catch w pętli
- Finally - cleanup zasobów
- Timeout - Promise.race()
- Race condition demo
- 3 ćwiczenia

### Czas: **45 minut** (15 teoria + 30 praktyka)

---

## 🚀 LEKCJA 4.3: Zaawansowane techniki

**Dokumenty:** [Week4-Day5-6-Lesson4.3.md](Week4-Day5-6-Lesson4.3.md)

### Co będziesz robić:
1. Rozróżnić Promise.all() i allSettled()
2. Implementować retry logic
3. Tworzyć debounce i throttle
4. Optymalizować performance
5. Pisać zaawansowany kod

### Główne koncepty:
- Promise.all() - przerywa na błędzie
- Promise.allSettled() - czeka na wszystkie
- Retry logic - ponawiaj próby
- Debounce - czekaj na zatrzymanie
- Throttle - limituj częstotliwość
- Exponential backoff

### Projekty/Ćwiczenia:
- Promise.all() vs allSettled()
- Retry logic (2 programy)
- Debounce demo
- Throttle demo
- Exponential backoff
- 3 ćwiczenia

### Czas: **50 minut** (15 teoria + 35 praktyka)

---

## 💎 LEKCJA 4.4: Sesja Praktyczna

**Dokumenty:** [Week4-Day7-Lesson4.4.md](Week4-Day7-Lesson4.4.md)

### Co będziesz robić:
1. Refaktoryzować callback → async/await
2. Budować multi-source data fetching
3. Implementować różne strategie
4. Obsługiwać timeouty i błędy
5. Stworzył pełny projekt

### Struktura projektu:
```
async-aggregator/
├── lib/
│   ├── logger.js        (Logger Helper)
│   ├── apiClient.js     (API Mocks)
│   └── aggregator.js    (5 Strategii)
└── app.js               (Main Application)
```

### 5 Strategii:
1. **Sekwencyjna** - jeden po drugim
2. **Równoległa** - Promise.all()
3. **Tolerancyjna** - Promise.allSettled()
4. **Z Timeoutami** - Promise.race()
5. **Retry + Fallback** - Odporna

### Czas: **60 minut** (50 kodowanie + 10 testowanie)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|------|
| 4.1 | [Week4-Day1-2-Lesson4.1.md](Week4-Day1-2-Lesson4.1.md) |
| 4.2 | [Week4-Day3-4-Lesson4.2.md](Week4-Day3-4-Lesson4.2.md) |
| 4.3 | [Week4-Day5-6-Lesson4.3.md](Week4-Day5-6-Lesson4.3.md) |
| 4.4 | [Week4-Day7-Lesson4.4.md](Week4-Day7-Lesson4.4.md) |

---

## ✅ CHECKLIST TYGODNIA 4

### Lekcja 4.1 (Async/Await):
- [ ] Przeczytałem teorię async/await
- [ ] Uruchomiłem 5 demo programów
- [ ] Porównałem Promise i async/await
- [ ] Zrozumiałem sekwencyjne vs równoległy
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 4.2 (Błędy):
- [ ] Obsługuję błędy w pętlach
- [ ] Używam finally do cleanup
- [ ] Implementuję timeouty
- [ ] Rozumiem race conditions
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 4.3 (Zaawansowane):
- [ ] Rozróżniam Promise.all() i allSettled()
- [ ] Implementuję retry logic
- [ ] Tworzę debounce
- [ ] Tworzę throttle
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 4.4 (Projekt):
- [ ] Refaktoryzowałem callback kod
- [ ] Stworzył logger helper
- [ ] Implementuję API mocks
- [ ] Testowałem 5 strategii
- [ ] Uruchomiłem pełny projekt

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 4 powinieneś umieć:

✅ **Async/Await:**
- Tworzyć async funkcje
- Używać await do czekania
- Try/catch do obsługi błędów
- Finally do cleanup

✅ **Edge Cases:**
- Try/catch w pętlach
- Timeouty z Promise.race()
- Unikać race conditions
- Bezpieczna asynchroniczność

✅ **Zaawansowane:**
- Promise.all() vs allSettled()
- Retry logic i exponential backoff
- Debounce i throttle
- Multi-source fetching

✅ **Praktyka:**
- Refactoring kod
- Różne strategie fetching
- Pełny projekt
- Debugowanie async kodu

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "Await poza async"

```javascript
// ❌ BŁĄD
const data = await fetchData();

// ✅ DOBRZE
async function main() {
  const data = await fetchData();
}
```

### "Pętla się przerywa"

```javascript
// ❌ BŁĄD - Jeden błąd = koniec pętli
try {
  for (let i = 0; i < 10; i++) {
    await riskyFunction(i);
  }
} catch (err) {
  // Pętla przerwana!
}

// ✅ DOBRZE - Try/catch w każdej iteracji
for (let i = 0; i < 10; i++) {
  try {
    await riskyFunction(i);
  } catch (err) {
    // Obsługuje błąd, pętla kontynuuje
  }
}
```

### "Promise.all() zamiast allSettled()"

```javascript
// ❌ Jeśli jeden się zawali - wszystko pada
const results = await Promise.all([api1(), api2(), api3()]);

// ✅ Dla niezawodności
const results = await Promise.allSettled([api1(), api2(), api3()]);
```

### "Brak timeoutów"

```javascript
// ❌ Może wisiać na zawsze
await fetchData();

// ✅ Z timeoutem
await Promise.race([
  fetchData(),
  new Promise((_, reject) =>
    setTimeout(() => reject(new Error('Timeout')), 5000)
  )
]);
```

### "Race condition"

```javascript
// ❌ Niezauważona race condition
let lastData = null;

button.onclick = async () => {
  const data = await fetchData();
  lastData = data;  // Która będzie ostatnia?
};

// ✅ Flaga do śledzenia
let latestRequestId = 0;

button.onclick = async () => {
  const requestId = ++latestRequestId;
  const data = await fetchData();
  
  if (requestId === latestRequestId) {
    lastData = data;
  }
};
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function
- developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await
- javascript.info/async-await

### Tutoriale:
- [YouTube] Async Await Masterclass
- [YouTube] Async/Await vs Promises
- [Article] Understanding Async/Await - Dev.to

### Praktyka:
- Zamień 10 Promise-based kodów na async/await
- Implementuj retry dla 3 różnych scenariuszy
- Stwórz debounce dla search API

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 4:

**Tydzień 5 czeka!**
- Lekcja 5.1: NPM init i package.json
- Lekcja 5.2: Instalacja pakietów
- Lekcja 5.3: Scripts i npm run
- Lekcja 5.4: Sesja praktyczna

### Przygotowanie:
1. Odśwież wiedzę o terminalu
2. Zapoznaj się z dokumentacją npm
3. Zaplanuj strukturę nowego projektu

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Zawsze await Promise** - nie zapomnij await!
2. **Try/catch jest bezpieczniejszy** - zawsze go używaj
3. **Timeouty są ważne** - dodaj je zawsze
4. **Race conditions są sneaky** - uważaj
5. **Promise.allSettled() jest bezpieczniejszy** - do wielu API
6. **Retry logic ratuje projekty** - implementuj go
7. **Debounce/Throttle oszczędzają bandwidth** - używaj

---

## 🎉 PODSUMOWANIE

**Tydzień 4 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 20+ programów
- ✅ 12+ ćwiczeń
- ✅ ~3.5 godziny nauki
- ✅ Async/Await OPANOWANY

Czego się nauczyłeś:
- ✅ Async/Await (prosty syntax)
- ✅ Error handling (bezpieczność)
- ✅ Edge cases (advanced)
- ✅ Praktyka (pełny projekt)

**Jesteś gotowy na Tydzień 5 (NPM)!**

---

**Data:** Tydzień 4 z 20 (20%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 5.1 - NPM Init

🚀 **Powodzenia na Tygodniu 5!** 🚀

---

## 📊 PORÓWNANIE ASYNC PODEJŚĆ

| Aspekt | Callback | Promise | Async/Await |
|--------|----------|---------|------------|
| **Czytelność** | ❌ Hell | ✅ Chain | ✅✅ Sync |
| **Error Handling** | ❌ Trudne | ✅ .catch() | ✅✅ Try/catch |
| **Sekwencja** | ❌ Zagn. | ✅ .then() | ✅✅ Natural |
| **Równoległy** | ❌ Skomplik. | ✅ .all() | ✅✅ Proste |
| **Debugowanie** | ❌ Trudne | ✅ Średnie | ✅✅ Łatwe |

---

## 🔗 PROGRESJA NAUKI

```
Tydzień 1: Fundamenty ✅
Tydzień 2: Moduły ✅
Tydzień 3: Promises ✅
Tydzień 4: Async/Await ✅
    ↓
Tydzień 5-6: NPM ← NASTĘPNIE
Tydzień 7-8: Express
Tydzień 9-10: MongoDB
Tygodnie 11-20: Zaawansowane
```

---

**Gratulacje! Async/Await to master!** 🎉