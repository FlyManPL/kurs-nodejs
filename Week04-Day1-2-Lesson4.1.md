# TYDZIEŃ 4 - DZIEŃ 1-2: Async/Await Basics

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć `async` funkcje
- Używać `await` do czekania na Promise
- Obsługiwać błędy z `try/catch`
- Porównywać async/await z Promise'ami
- Pisać czysty, czytelny asynchroniczny kod

## 2. CZAS POTRZEBNY

**40 minut** (10 min teoria + 30 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z lekcji 3.1-3.4 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Czym jest Async/Await?

Async/Await to **syntactic sugar** (słodzik syntaktyczny) nad Promise'ami. Pozwala na pisanie asynchronicznego kodu w stylu synchronicznym.

```javascript
// ❌ Callback Hell
fs.readFile('file.txt', (err, data) => {
  if (err) console.error(err);
  else console.log(data);
});

// ⚠️ Promises
readFileAsync('file.txt')
  .then(data => console.log(data))
  .catch(err => console.error(err));

// ✅ Async/Await
async function read() {
  try {
    const data = await readFileAsync('file.txt');
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
```

### 4.2 Składnia Async/Await

```javascript
// async - przygotowuje funkcję do await
async function myFunction() {
  // await - czeka na Promise
  const result = await somePromise();
  return result;
}

// Alternatywa: arrow function
const myFunction = async () => {
  const result = await somePromise();
  return result;
};
```

**Ważne:**
- `async` zwraca zawsze Promise!
- `await` może być tylko w `async` funkcji
- `await` czeka na Promise (pauzuje wykonanie)

### 4.3 Diagramy przepływu

**Promise Chain:**
```
Promise
  .then(r1 => Promise)
  .then(r2 => Promise)
  .then(r3 => console.log(r3))
  .catch(err => console.error(err))
```

**Async/Await (czyta się jak synchroniczny kod!):**
```
async function main() {
  const r1 = await Promise;      // czeka
  const r2 = await Promise;      // czeka
  const r3 = await Promise;      // czeka
  console.log(r3);
}
```

### 4.4 Try/Catch

```javascript
try {
  // Kod który może zrzucić błąd
  const data = await readFile('file.txt');
  console.log(data);
} catch (err) {
  // Obsługiwanie błędu
  console.error('Błąd:', err.message);
} finally {
  // Zawsze wykonaj (opcjonalne)
  console.log('Gotowe');
}
```

## 5. KROK PO KROKU

### Krok 1: Async Function - Podstawy

**Plik:** `1-async-basic.js`

```javascript
console.log('=== ASYNC FUNCTION - BASICS ===\n');

// Zwykła funkcja
function normalFunction() {
  return 42;
}

// Async funkcja
async function asyncFunction() {
  return 42;
}

console.log('1. Normalna funkcja:', normalFunction());
console.log('2. Async funkcja:', asyncFunction());
// async zwraca ZAWSZE Promise!

asyncFunction().then(result => {
  console.log('3. Wynik z async:', result);
});
```

**Uruchomienie:**
```bash
node 1-async-basic.js
```

**Output:**
```
=== ASYNC FUNCTION - BASICS ===

1. Normalna funkcja: 42
2. Async funkcja: Promise { <pending> }
3. Wynik z async: 42
```

### Krok 2: Await - Czekanie na Promise

**Plik:** `2-await-promise.js`

```javascript
console.log('=== AWAIT - CZEKANIE NA PROMISE ===\n');

// Symuluj API
function fetchData() {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve('✅ Dane z API');
    }, 2000);
  });
}

// ❌ BEZ AWAIT - Promise pozostaje pending
async function without_await() {
  console.log('1. Bez await:');
  const data = fetchData();
  console.log('   Wynik:', data);
}

// ✅ Z AWAIT - czeka na wynik
async function with_await() {
  console.log('2. Z await:');
  const data = await fetchData();
  console.log('   Wynik:', data);
}

// Uruchom
(async () => {
  await without_await();
  console.log();
  await with_await();
})();
```

**Uruchomienie:**
```bash
node 2-await-promise.js
```

**Output:**
```
=== AWAIT - CZEKANIE NA PROMISE ===

1. Bez await:
   Wynik: Promise { <pending> }
2. Z await:
   Wynik: ✅ Dane z API
```

### Krok 3: Try/Catch - Obsługa Błędów

**Plik:** `3-try-catch.js`

```javascript
console.log('=== TRY/CATCH - OBSŁUGA BŁĘDÓW ===\n');

// API która czasem się zawali
function fetchDataRandom() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const success = Math.random() > 0.5;
      if (success) {
        resolve('✅ Dane pobrane');
      } else {
        reject(new Error('❌ Błąd sieci'));
      }
    }, 1000);
  });
}

// ❌ BEZ try/catch - błąd niezłapany!
async function without_try_catch() {
  console.log('1. Bez try/catch:');
  const data = await fetchDataRandom();
  console.log('   Wynik:', data);
}

// ✅ Z try/catch - błąd obsługiwany
async function with_try_catch() {
  console.log('2. Z try/catch:');
  try {
    const data = await fetchDataRandom();
    console.log('   ✅ Sukces:', data);
  } catch (err) {
    console.log('   ❌ Złapany błąd:', err.message);
  } finally {
    console.log('   🏁 Finally zawsze się wykonuje');
  }
}

// Uruchom
(async () => {
  try {
    await without_try_catch();
  } catch (err) {
    console.log('   (Błąd niezłapany - catch na górnym poziomie)');
  }

  console.log();
  await with_try_catch();
})();
```

**Uruchomienie:**
```bash
node 3-try-catch.js
```

### Krok 4: Async/Await vs Promise

**Plik:** `4-async-vs-promise.js`

```javascript
console.log('=== ASYNC/AWAIT VS PROMISE ===\n');

function step1() {
  return new Promise(r => {
    setTimeout(() => r('Krok 1'), 500);
  });
}

function step2(data) {
  return new Promise(r => {
    setTimeout(() => r(`${data} → Krok 2`), 500);
  });
}

function step3(data) {
  return new Promise(r => {
    setTimeout(() => r(`${data} → Krok 3`), 500);
  });
}

// ⚠️ PROMISE CHAIN
console.log('--- Promise Chain ---');
console.time('Promise');

step1()
  .then(r => step2(r))
  .then(r => step3(r))
  .then(r => {
    console.log('Wynik:', r);
    console.timeEnd('Promise');
  })
  .catch(err => console.error(err));

// ✅ ASYNC/AWAIT
console.log('\n--- Async/Await ---');
console.time('Async');

(async () => {
  try {
    const r1 = await step1();
    const r2 = await step2(r1);
    const r3 = await step3(r2);
    console.log('Wynik:', r3);
    console.timeEnd('Async');
  } catch (err) {
    console.error(err);
  }
})();
```

**Output:**
```
--- Promise Chain ---

--- Async/Await ---
Wynik: Krok 1 → Krok 2 → Krok 3
Promise: 1500ms
Async: 1500ms
```

### Krok 5: Sekwencyjna vs Równoległa Obsługa

**Plik:** `5-sequential-vs-parallel.js`

```javascript
console.log('=== SEKWENCYJNA VS RÓWNOLEGŁA ===\n');

async function api1() {
  return new Promise(r => setTimeout(() => r('API 1'), 500));
}

async function api2() {
  return new Promise(r => setTimeout(() => r('API 2'), 300));
}

async function api3() {
  return new Promise(r => setTimeout(() => r('API 3'), 800));
}

// ❌ SEKWENCYJNA - jeden po drugim (czeka na każdy)
async function sequential() {
  console.log('1. SEKWENCYJNA (czeka na każdy):');
  console.time('sequential');

  const r1 = await api1();
  const r2 = await api2();
  const r3 = await api3();

  console.log('   Wyniki:', [r1, r2, r3]);
  console.timeEnd('sequential');
  console.log('   ⏱️  Razem: ~1600ms (500 + 300 + 800)\n');
}

// ✅ RÓWNOLEGŁA - wszystkie na raz
async function parallel() {
  console.log('2. RÓWNOLEGŁA (wszystkie naraz):');
  console.time('parallel');

  const results = await Promise.all([api1(), api2(), api3()]);

  console.log('   Wyniki:', results);
  console.timeEnd('parallel');
  console.log('   ⏱️  Razem: ~800ms (najdłuższy)');
}

// Uruchom
(async () => {
  await sequential();
  await parallel();
})();
```

**Output:**
```
1. SEKWENCYJNA (czeka na każdy):
   Wyniki: [ 'API 1', 'API 2', 'API 3' ]
sequential: 1602ms
   ⏱️  Razem: ~1600ms (500 + 300 + 800)

2. RÓWNOLEGŁA (wszystkie naraz):
   Wyniki: [ 'API 1', 'API 2', 'API 3' ]
parallel: 803ms
   ⏱️  Razem: ~800ms (najdłuższy)
```

## 6. KOD DO SKOPIOWANIA

### Szablon: Async Function z Error Handling

```javascript
async function main() {
  try {
    // Kod asynchroniczny
    const data = await somePromise();
    
    // Przetwarzanie
    const result = processData(data);
    
    return result;
  } catch (err) {
    console.error('Błąd:', err.message);
    throw err; // Rzuć dalej jeśli trzeba
  } finally {
    console.log('Cleanup');
  }
}

// Uruchom
main()
  .then(result => console.log('Sukces:', result))
  .catch(err => console.error('Niełapany błąd:', err));
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Napraw Async

```javascript
// ❌ BŁĄD
const data = await fetchData();  // Error: await poza async!

// ✅ DOBRZE
async function main() {
  const data = await fetchData();
}
```

### Ćwiczenie 2: Czy to zwraca Promise?

```javascript
async function test() {
  return 42;
}

console.log(test());  // Co się wyświetli?
// Odpowiedź: Promise { 42 }
```

### Ćwiczenie 3: Try/Catch

Dodaj try/catch do funkcji która czasem się zawala.

## 8. CZĘSTE BŁĘDY

### Błąd 1: Await poza async

```javascript
// ❌ BŁĄD
const data = await somePromise();

// ✅ DOBRZE
async function main() {
  const data = await somePromise();
}
```

### Błąd 2: Zapomnienie await

```javascript
// ❌ BŁĄD
async function main() {
  const data = fetchData();  // Bez await!
  console.log(data);  // Promise!
}

// ✅ DOBRZE
async function main() {
  const data = await fetchData();
  console.log(data);  // Rzeczywiste dane!
}
```

### Błąd 3: Błąd niezłapany

```javascript
// ❌ BŁĄD
async function main() {
  const data = await riskyFunction();
}

// ✅ DOBRZE
async function main() {
  try {
    const data = await riskyFunction();
  } catch (err) {
    console.error(err);
  }
}
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Async funkcje - zawsze zwracają Promise  
✅ Await - czeka na Promise  
✅ Try/catch - obsługa błędów  
✅ Finally - cleanup  
✅ Sekwencyjna vs równoległa  
✅ Porównanie z Promise'ami  

## 10. NASTĘPNA LEKCJA

**Lekcja 4.2: Obsługa błędów i edge cases**
- Try/catch w pętlach
- Finally w async funkcjach
- Timeouty i ograniczenia czasowe
- Race conditions

---

**Godzina**: 40 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4