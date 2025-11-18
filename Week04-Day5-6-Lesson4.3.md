# TYDZIEŃ 4 - DZIEŃ 5-6: Zaawansowane techniki

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Rozróżnić Promise.all() i Promise.allSettled()
- Implementować retry logic
- Tworzyć debounce i throttle dla async
- Optymalizować performance
- Pisać zaawansowany asynchroniczny kod

## 2. CZAS POTRZEBNY

**50 minut** (15 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z lekcji 4.1-4.2 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Promise.all() vs Promise.allSettled()

```javascript
// Promise.all() - przerywa na PIERWSZY błąd
Promise.all([p1, p2, p3])
  .then(results => {
    // Wszyscy sukces lub ONE FAILS = error
  })
  .catch(err => {
    // JEDEN BŁĄD = całość się zawala
  });

// Promise.allSettled() - czeka na WSZYSTKIE
Promise.allSettled([p1, p2, p3])
  .then(results => {
    // ZAWSZE sukces
    results.forEach(r => {
      if (r.status === 'fulfilled') {
        console.log('✅', r.value);
      } else {
        console.log('❌', r.reason);
      }
    });
  });
```

### 4.2 Retry Logic

```javascript
async function fetchWithRetry(fn, retries = 3) {
  for (let i = 0; i < retries; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i === retries - 1) throw err;
      console.log(`Retry ${i + 1}/${retries}`);
    }
  }
}
```

### 4.3 Debounce i Throttle

**Debounce** - czeka aż akcja się zatrzyma:
```
[click] [click] [click] --- [wait] → execute once
```

**Throttle** - wykonuje co N ms:
```
[click] → exec, [click] [click] [wait] → exec, [click] → exec
```

## 5. KROK PO KROKU

### Krok 1: Promise.all() vs allSettled()

**Plik:** `1-all-vs-allsettled.js`

```javascript
console.log('=== PROMISE.ALL() VS ALLSETTLED() ===\n');

// Symuluj API
function api(id, shouldFail = false) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (shouldFail) {
        reject(new Error(`❌ API ${id} failed`));
      } else {
        resolve(`✅ API ${id} OK`);
      }
    }, 500);
  });
}

// ❌ Promise.all() - przerywa na błędzie
async function using_all() {
  console.log('1. Promise.all() - PRZERYWA NA BŁĘDZIE:');
  
  try {
    const results = await Promise.all([
      api(1),
      api(2, true),  // ← Błąd!
      api(3)
    ]);
    
    console.log('Wyniki:', results);
  } catch (err) {
    console.log('   ❌ Błąd (i nie wiadomo co z api 3!):', err.message);
  }
  console.log();
}

// ✅ Promise.allSettled() - czeka na wszystkie
async function using_allsettled() {
  console.log('2. Promise.allSettled() - CZEKA NA WSZYSTKIE:');
  
  const results = await Promise.allSettled([
    api(1),
    api(2, true),  // ← Błąd
    api(3)
  ]);
  
  console.log('Wyniki:');
  results.forEach((r, i) => {
    if (r.status === 'fulfilled') {
      console.log(`  ${i}: ✅ ${r.value}`);
    } else {
      console.log(`  ${i}: ❌ ${r.reason.message}`);
    }
  });
}

// Uruchom
(async () => {
  await using_all();
  await using_allsettled();
})();
```

**Output:**
```
1. Promise.all() - PRZERYWA NA BŁĘDZIE:
   ❌ Błąd (i nie wiadomo co z api 3!): ❌ API 2 failed

2. Promise.allSettled() - CZEKA NA WSZYSTKIE:
Wyniki:
  0: ✅ ✅ API 1 OK
  1: ❌ ❌ API 2 failed
  2: ✅ ✅ API 3 OK
```

### Krok 2: Retry Logic

**Plik:** `2-retry-logic.js`

```javascript
console.log('=== RETRY LOGIC ===\n');

let attemptCount = 0;

// Symuluj API która czasem się zawala
function unreliableAPI() {
  attemptCount++;
  
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      // 50% szansy na sukces
      if (Math.random() > 0.5) {
        resolve(`✅ Attempt ${attemptCount} - Success!`);
      } else {
        reject(new Error(`❌ Attempt ${attemptCount} - Failed`));
      }
    }, 500);
  });
}

// ❌ BEZ RETRY - się zawala
async function without_retry() {
  console.log('1. ❌ BEZ RETRY:');
  
  try {
    const result = await unreliableAPI();
    console.log('   ', result);
  } catch (err) {
    console.log('   ', err.message);
    console.log('   (Nie spróbuję ponownie)\n');
  }
}

// ✅ Z RETRY
async function fetchWithRetry(fn, maxRetries = 3, delay = 500) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxRetries) {
        throw err;  // Ostatnia próba
      }
      
      console.log(`   ⏳ Retry ${attempt}/${maxRetries - 1}, czekam ${delay}ms...`);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}

async function with_retry() {
  console.log('2. ✅ Z RETRY (maks 3 próby):');
  
  try {
    const result = await fetchWithRetry(unreliableAPI, 3, 500);
    console.log('   ', result);
  } catch (err) {
    console.log('   ', err.message);
    console.log('   (Zmęczyłem się po 3 próbach)\n');
  }
}

// Uruchom
(async () => {
  attemptCount = 0;
  await without_retry();
  
  attemptCount = 0;
  await with_retry();
})();
```

### Krok 3: Debounce dla Async

**Plik:** `3-debounce.js`

```javascript
console.log('=== DEBOUNCE - ASYNC ===\n');

let callCount = 0;

// Symuluj expensive operation
async function expensiveAPI(query) {
  callCount++;
  console.log(`   🔍 Szukam: "${query}"`);
  
  return new Promise(resolve => {
    setTimeout(() => {
      resolve(`📊 Wyniki dla: "${query}" (Call #${callCount})`);
    }, 1000);
  });
}

// Debounce Helper
function debounce(fn, delay) {
  let timeout;
  
  return async function debounced(...args) {
    clearTimeout(timeout);
    
    return new Promise(resolve => {
      timeout = setTimeout(async () => {
        const result = await fn(...args);
        resolve(result);
      }, delay);
    });
  };
}

// Bez debounce - każde wpisanie = API call
async function without_debounce() {
  console.log('1. ❌ BEZ DEBOUNCE (5 wpisań):');
  
  const searches = ['n', 'no', 'nod', 'node', 'nodejs'];
  
  for (const query of searches) {
    console.log(`   Wpisuję: "${query}"`);
    const result = await expensiveAPI(query);
    console.log(`   ✅ ${result}`);
  }
  
  console.log(`   💔 Razem ${callCount} API calls!\n`);
}

// Z debounce - czeka aż się zatrzymasz
async function with_debounce() {
  console.log('2. ✅ Z DEBOUNCE (1000ms delay):');
  
  callCount = 0;
  const debouncedSearch = debounce(expensiveAPI, 1000);
  
  const searches = ['n', 'no', 'nod', 'node', 'nodejs'];
  const promises = [];
  
  for (const query of searches) {
    console.log(`   Wpisuję: "${query}"`);
    promises.push(debouncedSearch(query));
  }
  
  console.log('   ⏳ Czekam na ostatnie wpisanie...');
  const result = await promises[promises.length - 1];
  console.log(`   ✅ ${result}`);
  console.log(`   💚 Razem ${callCount} API call!\n`);
}

// Uruchom
(async () => {
  callCount = 0;
  await without_debounce();
  
  await with_debounce();
})();
```

### Krok 4: Throttle dla Async

**Plik:** `4-throttle.js`

```javascript
console.log('=== THROTTLE - ASYNC ===\n');

let callCount = 0;

async function trackingAPI() {
  callCount++;
  return new Promise(resolve => {
    setTimeout(() => {
      resolve(`📍 Call #${callCount} at ${new Date().toLocaleTimeString()}`);
    }, 100);
  });
}

// Throttle Helper
function throttle(fn, interval) {
  let lastCall = 0;
  let timeout;
  
  return async function throttled(...args) {
    const now = Date.now();
    
    if (now - lastCall >= interval) {
      lastCall = now;
      return await fn(...args);
    } else {
      // Zaplanuj na później
      return new Promise(resolve => {
        clearTimeout(timeout);
        timeout = setTimeout(async () => {
          lastCall = Date.now();
          const result = await fn(...args);
          resolve(result);
        }, interval - (now - lastCall));
      });
    }
  };
}

// Bez throttle - każdy click = API
async function without_throttle() {
  console.log('1. ❌ BEZ THROTTLE (5 szybkich clicków):');
  
  for (let i = 0; i < 5; i++) {
    console.log(`   Click ${i + 1}`);
    const result = await trackingAPI();
    console.log(`   ${result}`);
  }
  
  console.log(`   💔 Razem ${callCount} API calls\n`);
}

// Z throttle - max 1 call / 500ms
async function with_throttle() {
  console.log('2. ✅ Z THROTTLE (500ms interval):');
  
  callCount = 0;
  const throttledTrack = throttle(trackingAPI, 500);
  
  for (let i = 0; i < 5; i++) {
    console.log(`   Click ${i + 1}`);
    const result = await throttledTrack();
    console.log(`   ${result}`);
  }
  
  console.log(`   💚 Razem ${callCount} API calls\n`);
}

// Uruchom
(async () => {
  await without_throttle();
  await with_throttle();
})();
```

### Krok 5: Exponential Backoff

**Plik:** `5-exponential-backoff.js`

```javascript
console.log('=== EXPONENTIAL BACKOFF ===\n');

let attemptCount = 0;

function flakeyAPI() {
  attemptCount++;
  
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (attemptCount < 3) {
        reject(new Error('Server busy'));
      } else {
        resolve('✅ Success');
      }
    }, 100);
  });
}

// Exponential Backoff: 1s, 2s, 4s, 8s...
async function fetchWithExponentialBackoff(fn, maxRetries = 5) {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxRetries - 1) throw err;
      
      // Exponential delay: 2^attempt * 1000ms
      const delay = Math.pow(2, attempt) * 1000;
      console.log(`   Attempt ${attempt + 1} failed, czekam ${delay}ms...`);
      
      await new Promise(r => setTimeout(r, delay));
    }
  }
}

async function demo() {
  console.log('Exponential Backoff Demo:');
  
  try {
    const result = await fetchWithExponentialBackoff(flakeyAPI, 5);
    console.log('✅', result);
  } catch (err) {
    console.log('❌', err.message);
  }
}

demo();
```

## 6. KOD DO SKOPIOWANIA

Wszystkie kody znajdują się wyżej (5 plików).

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Promise.allSettled()

Przestal wszystkie 3 API i obsłuż sukcesy i błędy:

```javascript
const results = await Promise.allSettled([api1(), api2(), api3()]);
```

### Ćwiczenie 2: Retry Helper

Stwórz generyczną funkcję `retry()` z max próbami.

### Ćwiczenie 3: Search Debounce

Zaimplementuj pole wyszukiwania z debounce.

## 8. CZĘSTE BŁĘDY

### Błąd 1: Promise.all() zamiast allSettled()

```javascript
// ❌ BŁĄD - jeśli jeden API się zawali
const results = await Promise.all([api1(), api2(), api3()]);

// ✅ DOBRZE - dla bardzie niezawodnych API
const results = await Promise.allSettled([api1(), api2(), api3()]);
```

### Błąd 2: Brak delay w retry

```javascript
// ❌ BŁĄD - retry bez przerwy (spam)
for (let i = 0; i < 3; i++) {
  await retryFunction();  // Bez delay!
}

// ✅ DOBRZE - z delay
for (let i = 0; i < 3; i++) {
  try {
    return await retryFunction();
  } catch (err) {
    if (i === 2) throw err;
    await new Promise(r => setTimeout(r, 1000));
  }
}
```

### Błąd 3: Zapomnienie await w debounce

```javascript
// ❌ BŁĄD
function debounce(fn, delay) {
  let timeout;
  return function(...args) {  // Brak async!
    clearTimeout(timeout);
    timeout = setTimeout(() => {
      fn(...args);  // Brak await!
    }, delay);
  };
}

// ✅ DOBRZE
function debounce(fn, delay) {
  let timeout;
  return async function(...args) {
    clearTimeout(timeout);
    timeout = setTimeout(async () => {
      await fn(...args);
    }, delay);
  };
}
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Promise.all() vs Promise.allSettled()  
✅ Retry Logic - ponawiaj próby  
✅ Debounce - czekaj na zatrzymanie  
✅ Throttle - limituj częstotliwość  
✅ Exponential Backoff - sprytne opóźnienia  

## 10. NASTĘPNA LEKCJA

**Lekcja 4.4: Sesja Praktyczna**
- Refactoring callback-based kodu
- Aplikacja pobierająca dane z wielu źródeł
- Obsługa czasów oczekiwania i błędów
- Pełny projekt

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7