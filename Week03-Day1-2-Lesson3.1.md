# TYDZIEŃ 3 - DZIEŃ 1-2: Event Loop i Non-blocking I/O

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz rozumieć:
- Jak działa Event Loop w Node.js
- Różnicę między blokującymi a nieblokującymi operacjami
- Makrotasks vs microtasks
- Dlaczego Node.js jest szybki dla I/O
- Jak debugować problemy z asynchroniczością

## 2. CZAS POTRZEBNY

**40 minut** (15 min teoria + 25 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z Tygodnia 1-2 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Event Loop - Serce Node.js

Event Loop to **pętla**, która ciągle sprawdza czy jest coś do zrobienia:

```
┌─────────────────────────────────┐
│  Kod synchroniczny              │
│  (variables, functions)         │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│  EVENT LOOP - nieskończona pętla│
│                                 │
│  Czy są zdarzenia?              │
│  ├─ setTimeout/setInterval      │
│  ├─ Promise resolutions         │
│  ├─ fs operacje                 │
│  ├─ HTTP requesty               │
│  └─ Custom events               │
│                                 │
│  TAK → Wykonaj callback         │
│  NIE → Wyjdź                    │
└─────────────────────────────────┘
```

### 4.2 Blokujące vs Nieblokujące

**Blokujące (Synchroniczne):**
```
┌─────────────────────────────────┐
│ Przeczytaj plik 1 (2 sekundy)   │ ← Program czeka!
│ Przeczytaj plik 2 (2 sekundy)   │
│ Przeczytaj plik 3 (2 sekundy)   │
│ RAZEM: 6 sekund                 │
└─────────────────────────────────┘
```

**Nieblokujące (Asynchroniczne):**
```
┌────────────────────────────────────┐
│ Zacznij czytanie pliku 1           │
│ Zacznij czytanie pliku 2           │
│ Zacznij czytanie pliku 3           │
│ Rób inne rzeczy (nie czekaj!)      │
│                                    │
│ Plik 1 gotowy → callback()         │
│ Plik 2 gotowy → callback()         │
│ Plik 3 gotowy → callback()         │
│ RAZEM: ~2 sekundy                  │
└────────────────────────────────────┘
```

### 4.3 Fazy Event Loop

Event Loop ma **6 faz**:

```
┌─────────────────────────────────────┐
│  1. TIMERS                          │
│     setTimeout(), setInterval()     │
├─────────────────────────────────────┤
│  2. PENDING I/O CALLBACKS           │
│     Zdaleone operacje I/O           │
├─────────────────────────────────────┤
│  3. IDLE, PREPARE                   │
│     Wewnętrzne (ignoruj)            │
├─────────────────────────────────────┤
│  4. POLL                            │
│     Czekaj na nowe zdarzenia        │
├─────────────────────────────────────┤
│  5. CHECK                           │
│     setImmediate()                  │
├─────────────────────────────────────┤
│  6. CLOSE CALLBACKS                 │
│     Zamykanie połączeń              │
└─────────────────────────────────────┘
```

### 4.4 Microtasks vs Macrotasks

**Microtasks** (mała kolejka - szybkie):
- Promise.then()
- queueMicrotask()
- process.nextTick() (V8 internal)

**Macrotasks** (duża kolejka - wolniejsze):
- setTimeout()
- setInterval()
- fs.readFile()
- HTTP request

```
┌─────────────────────────┐
│  Kod synchroniczny      │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Microtasks Queue       │
│  (Promise.then...)      │
│  (Wykonaj wszystkie)    │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  ONE Macrotask          │
│  (setTimeout...)        │
│  (Wykonaj jeden)        │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Microtasks Queue       │
│  (Promise.then...)      │
│  (Wykonaj wszystkie)    │
└──────────────────────────┘
```

## 5. KROK PO KROKU

### Projekt: Event Loop Visualization

**Cel:** Zrozumieć dokładnie jak Event Loop pracuje

### Krok 1: Blokujący kod

**Plik:** `1-blocking.js`

```javascript
console.log('=== BLOKUJĄCY KOD ===\n');

// Funkcja do symulacji pracy
function doWork(duration) {
  const start = Date.now();
  while (Date.now() - start < duration) {
    // Pusta pętla - blokuje!
  }
}

console.log('Start:', new Date().toLocaleTimeString('pl-PL'));

// Blokujący kod
doWork(2000);  // Czeka 2 sekundy
console.log('Po pracy 1:', new Date().toLocaleTimeString('pl-PL'));

doWork(2000);  // Czeka 2 sekundy
console.log('Po pracy 2:', new Date().toLocaleTimeString('pl-PL'));

console.log('RAZEM: ~4 sekundy');
```

**Uruchomienie:**
```bash
node 1-blocking.js
```

**Output:**
```
=== BLOKUJĄCY KOD ===

Start: 20:30:00
Po pracy 1: 20:30:02
Po pracy 2: 20:30:04
RAZEM: ~4 sekundy
```

### Krok 2: Nieblokujący kod

**Plik:** `2-non-blocking.js`

```javascript
console.log('=== NIEBLOKUJĄCY KOD ===\n');

console.log('Start:', new Date().toLocaleTimeString('pl-PL'));

// setTimeout - nieblokujący!
setTimeout(() => {
  console.log('Callback 1:', new Date().toLocaleTimeString('pl-PL'));
}, 2000);

setTimeout(() => {
  console.log('Callback 2:', new Date().toLocaleTimeString('pl-PL'));
}, 2000);

console.log('Koniec synchronicznego kodu:', new Date().toLocaleTimeString('pl-PL'));
console.log('RAZEM: ~2 sekundy\n');
```

**Uruchomienie:**
```bash
node 2-non-blocking.js
```

**Output:**
```
=== NIEBLOKUJĄCY KOD ===

Start: 20:30:00
Koniec synchronicznego kodu: 20:30:00
RAZEM: ~2 sekundy

Callback 1: 20:30:02
Callback 2: 20:30:02
```

### Krok 3: Event Loop Fazy

**Plik:** `3-event-loop-phases.js`

```javascript
console.log('=== EVENT LOOP FAZY ===\n');

console.log('1. Synchroniczny kod (main stack)');

// TIMERS - faza 1
setTimeout(() => {
  console.log('2. TIMERS faza - setTimeout callback');
}, 0);

// MICROTASKS - promise
Promise.resolve().then(() => {
  console.log('3. MICROTASKS - Promise.then()');
});

// setImmediate - faza 5 (CHECK)
setImmediate(() => {
  console.log('5. CHECK faza - setImmediate callback');
});

console.log('1b. Koniec synchronicznego kodu\n');

// Kolejność:
// 1. Synchroniczny kod
// 2. Microtasks (Promise)
// 3. setTimeout (Timer)
// 4. setImmediate (Check)
```

**Uruchomienie:**
```bash
node 3-event-loop-phases.js
```

**Output:**
```
=== EVENT LOOP FAZY ===

1. Synchroniczny kod (main stack)
1b. Koniec synchronicznego kodu

3. MICROTASKS - Promise.then()
2. TIMERS faza - setTimeout callback
5. CHECK faza - setImmediate callback
```

### Krok 4: Microtasks vs Macrotasks

**Plik:** `4-microtasks-vs-macrotasks.js`

```javascript
console.log('=== MICROTASKS VS MACROTASKS ===\n');

console.log('Start');

// Macrotask
setTimeout(() => {
  console.log('setTimeout (macrotask)');
  
  // Microtask wewnątrz macrotask
  Promise.resolve().then(() => {
    console.log('  Promise wewnątrz setTimeout');
  });
}, 0);

// Microtask
Promise.resolve()
  .then(() => {
    console.log('Promise 1 (microtask)');
  })
  .then(() => {
    console.log('Promise 2 (microtask)');
  });

// Kolejny macrotask
setImmediate(() => {
  console.log('setImmediate (macrotask)');
});

console.log('Koniec\n');

// Kolejność:
// 1. Start
// 2. Koniec (synchroniczny kod)
// 3. Promise 1 (microtask queue)
// 4. Promise 2 (microtask queue)
// 5. setTimeout (macrotask - timers)
// 6. Promise wewnątrz setTimeout (microtask)
// 7. setImmediate (macrotask - check)
```

**Uruchomienie:**
```bash
node 4-microtasks-vs-macrotasks.js
```

### Krok 5: Praktyka - FS operacje

**Plik:** `5-fs-eventloop.js`

```javascript
const fs = require('fs');

console.log('=== FS OPERACJE (Event Loop w akcji) ===\n');

console.log('1. Start');

// Synchroniczne - blokuje
console.log('2. Synchroniczny kod');
const data = fs.readFileSync('data.txt', 'utf8');
console.log('3. Plik przeczytany (synchronicznie)');

// Asynchroniczne - NOT blokuje
console.log('4. Zaczynam czytać asynchronicznie...');
fs.readFile('data.txt', 'utf8', (err, data) => {
  console.log('6. Plik przeczytany (asynchronicznie)');
});

console.log('5. Koniec synchronicznego kodu\n');

// Kolejność:
// 1. Start
// 2. Synchroniczny kod
// 3. Plik przeczytany (synchronicznie)
// 4. Zaczynam czytać asynchronicznie
// 5. Koniec synchronicznego kodu
// [Event Loop czeka na FS]
// 6. Plik przeczytany (asynchronicznie)
```

**Przygotuj plik:**
```bash
echo "Zawartość testowego pliku" > data.txt
```

**Uruchomienie:**
```bash
node 5-fs-eventloop.js
```

## 6. KOD DO SKOPIOWANIA

### Event Loop Diagram (ASCII)

```javascript
console.log(`
┌────────────────────────────────────┐
│     V8 ENGINE - JavaScript         │
├────────────────────────────────────┤
│ Call Stack (funkcje w trakcie)     │
│ Scope Stack (zmienne)              │
└────────────────────────────────────┘
              ▲
              │ (callback/promise)
┌────────────────────────────────────┐
│        LIBUV - Event Loop           │
│                                    │
│ 1. Timers Queue (setTimeout)       │
│ 2. Pending I/O Queue (fs, http)    │
│ 3. Idle, Prepare (internal)        │
│ 4. Poll Queue (nowe I/O events)    │
│ 5. Check Queue (setImmediate)      │
│ 6. Close Queue (cleanup)           │
└────────────────────────────────────┘
              ▲
              │
       EXTERNAL
       (OS, System)
`);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Przewidź kolejność

Jaka będzie kolejność output'u?

```javascript
console.log('A');

setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
setImmediate(() => console.log('D'));

console.log('E');
```

**Odpowiedź:** A → E → C → B → D

### Ćwiczenie 2: Nested Promises

```javascript
Promise.resolve()
  .then(() => {
    console.log('1');
    return Promise.resolve();
  })
  .then(() => {
    console.log('2');
  });

setTimeout(() => {
  console.log('3');
}, 0);
```

Jaka kolejność?

### Ćwiczenie 3: Complex

Jaką kolejność będzie miał output?

```javascript
fs.readFile('file.txt', () => {
  console.log('File read');
});

setTimeout(() => {
  console.log('Timeout');
}, 0);

Promise.resolve().then(() => {
  console.log('Promise');
});
```

## 8. CZĘSTE BŁĘDY

### Błąd 1: "setTimeout([ms]) jest dokładny"

```javascript
// ❌ BŁĄD
setTimeout(() => {
  console.log('Dokładnie po 1000ms');
}, 1000);

// ✅ DOBRZE
// setTimeout to MINIMUM - może być drużej!
setTimeout(() => {
  console.log('Przynajmniej 1000ms, ale może drużej');
}, 1000);
```

### Błąd 2: Callback Hell

```javascript
// ❌ BARDZO ŹLE
fs.readFile('1.txt', (err, d1) => {
  fs.readFile('2.txt', (err, d2) => {
    fs.readFile('3.txt', (err, d3) => {
      fs.readFile('4.txt', (err, d4) => {
        // Zaokopany w zagnieżdżeniu!
      });
    });
  });
});

// ✅ BĘDZIE LEPIEJ
// Użyj Promises lub async/await (następne lekcje)
```

### Błąd 3: Nie rozumieć Event Loop

```javascript
// ❌ Myślisz że to równoczesnie
fs.readFileSync('file.txt');  // Blokuje!
setTimeout(() => {}, 1000);   // Czeka!
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Event Loop - pęta która wszystko obsługuje  
✅ Blokujący vs nieblokujący kod  
✅ 6 faz Event Loop  
✅ Microtasks vs Macrotasks  
✅ Dlaczego Promise jest szybszy niż setTimeout  
✅ Jak debugować asynchroniczne problemy  

## 10. NASTĘPNA LEKCJA

**Lekcja 3.2: Callbacki i Callback Hell**
- Definiowanie callback functions
- Problemy z zagnieżdżaniem
- Rozwiązania

---

**Godzina**: 40 min  
**Typ**: Teoretyczna + praktyka  
**Następna lekcja**: Jutro lub pojutrze