# TYDZIEŃ 3 - DZIEŃ 5-6: Promisy

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć Promise od zera
- Używać `.then()`, `.catch()`, `.finally()`
- Łańcuchować Promisy
- Pracować z `Promise.all()` i `Promise.race()`
- Obsługiwać błędy w Promise

## 2. CZAS POTRZEBNY

**45 minut** (15 min teoria + 30 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z lekcji 3.1-3.2 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Struktura Promise

```javascript
const myPromise = new Promise((resolve, reject) => {
  // resolve(value)  - sukces ✅
  // reject(error)   - błąd ❌
});

myPromise
  .then(result => {})    // Jeśli sukces
  .catch(error => {})    // Jeśli błąd
  .finally(() => {});    // Zawsze
```

**Promise to "obietnica" przyszłego wyniku:**

```
Promise(executor)
    │
    ├─ resolve(value) ─→ .then(result => {})
    │
    └─ reject(error) ──→ .catch(error => {})
         (zawsze)
         └─ .finally(() => {})
```

### 4.2 3 Stany Promise

```
┌─────────────────────┐
│    PENDING          │ (oczekuje)
│   (początkowy)      │
└──────────┬──────────┘
           │
    ┌──────┴──────┐
    │             │
    ▼             ▼
┌─────────┐  ┌──────────┐
│FULFILLED│  │ REJECTED │
│(spełniony)│(odrzucony)│
└─────────┘  └──────────┘
    │             │
    ▼             ▼
 .then()       .catch()
```

**Raz zmieniony stan - nie zmienia się!**

```javascript
const promise = new Promise((resolve, reject) => {
  resolve('OK');
  reject('ERROR');  // ← Ignorowane, już resolved!
});
```

### 4.3 Handler Funkcje

**Handler = funkcja w .then() lub .catch()**

```javascript
promise
  .then(
    (result) => {         // ✅ Success Handler
      console.log(result);
      return newPromise;  // WAŻNE: Return dla chaining!
    },
    (error) => {          // ❌ Error Handler (alt do .catch)
      console.error(error);
    }
  )
  .catch((error) => {     // ❌ Error Handler (lepiej)
    console.error(error);
  })
  .finally(() => {        // Zawsze
    console.log('Ukończono');
  });
```

### 4.4 Łańcuchowanie (Chaining)

```javascript
// Promise Chain
getUser()                  // Promise
  .then(user => getOrders(user))  // Return Promise
  .then(orders => filterOrders(orders))  // Return Promise
  .then(filtered => console.log(filtered))  // Koniec
  .catch(err => console.error(err))  // Wszędzie obsługiwane!
  .finally(() => console.log('Koniec'));  // Zawsze
```

**Ważne: Każdy .then() MUSI zwrócić coś!**

## 5. KROK PO KROKU

### Krok 1: Promise - Podstawy

**Plik:** `1-promise-basic.js`

```javascript
console.log('=== PROMISE - PODSTAWY ===\n');

// Utwórz Promise
const myPromise = new Promise((resolve, reject) => {
  console.log('1. Promise wykonuje się...');
  
  setTimeout(() => {
    const success = true;
    
    if (success) {
      console.log('2. Sukces! Wołam resolve()');
      resolve('✅ Dane zostały pobrane!');
    } else {
      console.log('2. Błąd! Wołam reject()');
      reject('❌ Coś poszło nie tak');
    }
  }, 1000);
});

console.log('3. Po utworzeniu Promise\n');

// Konsumuj Promise
myPromise
  .then((result) => {
    console.log('4. .then() - Wynik:', result);
  })
  .catch((error) => {
    console.log('4. .catch() - Błąd:', error);
  })
  .finally(() => {
    console.log('5. .finally() - Promise zakończony\n');
  });

console.log('6. Po zdefiniowaniu .then()/.catch()\n');

// Kolejność:
// 1, 3, 6 → [czeka 1s] → 2, 4 lub .catch(), 5
```

**Uruchomienie:**
```bash
node 1-promise-basic.js
```

### Krok 2: Success vs Rejection

**Plik:** `2-promise-success-reject.js`

```javascript
console.log('=== SUCCESS VS REJECTION ===\n');

// Promise z SUCCESS
console.log('--- Promise SUCCESS ---');
const successPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve('✅ Dane dostępne!');
  }, 500);
});

successPromise
  .then(result => console.log('Wynik:', result))
  .catch(err => console.log('Błąd:', err))
  .finally(() => console.log('Gotowe\n'));

// Promise z REJECTION
console.log('--- Promise REJECTION ---');
const rejectionPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    reject(new Error('❌ Połączenie nie powiodło się'));
  }, 500);
});

rejectionPromise
  .then(result => console.log('Wynik:', result))
  .catch(err => console.log('Złapany błąd:', err.message))
  .finally(() => console.log('Gotowe\n'));
```

**Output:**
```
--- Promise SUCCESS ---
Wynik: ✅ Dane dostępne!
Gotowe

--- Promise REJECTION ---
Złapany błąd: ❌ Połączenie nie powiodło się
Gotowe
```

### Krok 3: Promise Chaining

**Plik:** `3-promise-chaining.js`

```javascript
console.log('=== PROMISE CHAINING ===\n');

// Funkcje zwracające Promisy
function step1() {
  return new Promise(resolve => {
    console.log('Krok 1: Pobieranie danych z API...');
    setTimeout(() => {
      resolve({ userId: 1, name: 'Alice' });
    }, 500);
  });
}

function step2(userData) {
  return new Promise(resolve => {
    console.log(`Krok 2: Przetwarzanie danych dla ${userData.name}...`);
    setTimeout(() => {
      resolve({ ...userData, processed: true });
    }, 500);
  });
}

function step3(data) {
  return new Promise(resolve => {
    console.log('Krok 3: Zapis do bazy danych...');
    setTimeout(() => {
      resolve({ ...data, saved: true });
    }, 500);
  });
}

// Łańcuchowanie
console.time('Łańcuchowanie');

step1()
  .then(data1 => {
    console.log('  Otrzymano:', data1);
    return step2(data1);
  })
  .then(data2 => {
    console.log('  Przetworzone:', data2);
    return step3(data2);
  })
  .then(finalData => {
    console.log('  Ostateczne:', finalData);
    console.timeEnd('Łańcuchowanie');
  })
  .catch(error => {
    console.error('❌ Błąd w łańcuchu:', error);
  });
```

**Output:**
```
Krok 1: Pobieranie danych z API...
  Otrzymano: { userId: 1, name: 'Alice' }
Krok 2: Przetwarzanie danych dla Alice...
  Przetworzone: { userId: 1, name: 'Alice', processed: true }
Krok 3: Zapis do bazy danych...
  Ostateczne: { userId: 1, name: 'Alice', processed: true, saved: true }
Łańcuchowanie: 1500ms
```

### Krok 4: Promise.all() - Równoległa Obsługa

**Plik:** `4-promise-all.js`

```javascript
console.log('=== PROMISE.ALL() - Równoległa obsługa ===\n');

// Funkcje zwracające Promisy
function fetchAPI1() {
  return new Promise(resolve => {
    setTimeout(() => resolve('API 1 - 500ms'), 500);
  });
}

function fetchAPI2() {
  return new Promise(resolve => {
    setTimeout(() => resolve('API 2 - 300ms'), 300);
  });
}

function fetchAPI3() {
  return new Promise(resolve => {
    setTimeout(() => resolve('API 3 - 800ms'), 800);
  });
}

console.log('Pobieranie z 3 API równocześnie...\n');
console.time('Promise.all()');

// Promise.all() - czeka na wszystkie
Promise.all([
  fetchAPI1(),
  fetchAPI2(),
  fetchAPI3()
])
  .then(results => {
    console.log('✅ Wszystkie wyniki:');
    results.forEach((r, i) => {
      console.log(`  ${i + 1}. ${r}`);
    });
    console.timeEnd('Promise.all()');
    console.log('(Chwila czekania: 800ms - najdłuższy)');
  })
  .catch(error => {
    console.error('❌ BŁĄD w jakimkolwiek Promise:', error);
  });
```

**Output:**
```
Pobieranie z 3 API równocześnie...

✅ Wszystkie wyniki:
  1. API 1 - 500ms
  2. API 2 - 300ms
  3. API 3 - 800ms
Promise.all(): 800ms
(Chwila czekania: 800ms - najdłuższy)
```

### Krok 5: Promise.race() - Wyścig

**Plik:** `5-promise-race.js`

```javascript
console.log('=== PROMISE.RACE() - Wyścig ===\n');

function fetchAPI1() {
  return new Promise(resolve => {
    setTimeout(() => resolve('API 1 - 500ms'), 500);
  });
}

function fetchAPI2() {
  return new Promise(resolve => {
    setTimeout(() => resolve('API 2 - 300ms'), 300);
  });
}

function fetchAPI3() {
  return new Promise(resolve => {
    setTimeout(() => resolve('API 3 - 800ms'), 800);
  });
}

console.log('Wyścig - zwraca pierwszą!\n');
console.time('Promise.race()');

// Promise.race() - zwraca PIERWSZY gotowy
Promise.race([
  fetchAPI1(),
  fetchAPI2(),
  fetchAPI3()
])
  .then(result => {
    console.log('🏆 Zwycięzca:', result);
    console.timeEnd('Promise.race()');
    console.log('(Chwila czekania: 300ms - najszybszy)');
  })
  .catch(error => {
    console.error('❌ Błąd:', error);
  });
```

**Output:**
```
Wyścig - zwraca pierwszą!

🏆 Zwycięzca: API 2 - 300ms
Promise.race(): 300ms
(Chwila czekania: 300ms - najszybszy)
```

### Krok 6: Promisify - FS z Promise

**Plik:** `6-promise-fs.js`

```javascript
const fs = require('fs');

console.log('=== PROMISE Z FS OPERACJAMI ===\n');

// Promisify FS
function readFileAsync(filename) {
  return new Promise((resolve, reject) => {
    fs.readFile(filename, 'utf8', (err, data) => {
      if (err) {
        reject(err);
      } else {
        resolve(data);
      }
    });
  });
}

// Przygotuj plik
fs.writeFileSync('input.txt', 'Hello World\nTest 123');

// Praktyka
console.log('1. Czytam input.txt...');

readFileAsync('input.txt')
  .then(data => {
    console.log(`2. Przeczytano ${data.length} znaków`);
    return data.toUpperCase();
  })
  .then(uppercase => {
    console.log('3. Zamieniam na wielkie litery');
    console.log('Zawartość:', uppercase);
  })
  .catch(error => {
    console.error('❌ Błąd:', error.message);
  })
  .finally(() => {
    console.log('\n✅ Operacja zakończona');
  });
```

## 6. KOD DO SKOPIOWANIA

### Szablon: Promisify Callback

```javascript
function promisify(fn) {
  return (...args) => {
    return new Promise((resolve, reject) => {
      fn(...args, (err, result) => {
        if (err) reject(err);
        else resolve(result);
      });
    });
  };
}

// Użycie
const readAsync = promisify(fs.readFile);
readAsync('file.txt', 'utf8')
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Własny Promise

Stwórz Promise, który resolve'a się po 2 sekundach z liczbą:

```javascript
const myPromise = new Promise(resolve => {
  setTimeout(() => {
    resolve(42);
  }, 2000);
});

myPromise.then(num => console.log('Liczba:', num));
```

### Ćwiczenie 2: Error Handling

Stwórz Promise, który reject'a się z błędem:

```javascript
const errorPromise = new Promise((resolve, reject) => {
  reject(new Error('Coś poszło źle!'));
});

errorPromise
  .then(r => console.log(r))
  .catch(err => console.error('Złapany:', err.message));
```

### Ćwiczenie 3: Chain 3 Operacje

Łańcuchowe 3 operacje z danymi:

```javascript
function step1() { return new Promise(r => r('dane1')); }
function step2(d) { return new Promise(r => r(d + ' + dane2')); }
function step3(d) { return new Promise(r => r(d + ' + dane3')); }

step1()
  .then(d => step2(d))
  .then(d => step3(d))
  .then(d => console.log('Wynik:', d));
```

## 8. CZĘSTE BŁĘDY

### Błąd 1: Brak Return w .then()

```javascript
// ❌ BŁĄD
promise
  .then(result => {
    processData(result);  // Brak return!
  })
  .then(processedData => {
    console.log(processedData);  // undefined!
  });

// ✅ DOBRZE
promise
  .then(result => {
    return processData(result);  // Return!
  })
  .then(processedData => {
    console.log(processedData);  // OK
  });
```

### Błąd 2: Zagnieżdzenie w Promise

```javascript
// ❌ Callback Hell w Promise
promise.then(r1 => {
  promise.then(r2 => {
    promise.then(r3 => {
      // Zagnieżdzenie!
    });
  });
});

// ✅ Łańcuchowanie
promise
  .then(r1 => promise)
  .then(r2 => promise)
  .then(r3 => {
    // Czystsze!
  });
```

### Błąd 3: Brak .catch()

```javascript
// ❌ BŁĄD - błąd niezłapany
promise.then(r => console.log(r));

// ✅ DOBRZE - z error handling
promise
  .then(r => console.log(r))
  .catch(e => console.error(e));
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Promise - struktura i stany  
✅ .then() - obsługa sukcesu  
✅ .catch() - obsługa błędów  
✅ .finally() - czyszczenie  
✅ Łańcuchowanie Promisy  
✅ Promise.all() - równoległa obsługa  
✅ Promise.race() - wyścig  
✅ Promisify - zamiana callback → Promise  

## 10. NASTĘPNA LEKCJA

**Lekcja 3.4: Sesja Praktyczna**
- Konwersja callback → Promise
- Pełne operacje na plikach
- Rzeczywiste scenariusze
- Kombinowanie wszystkich technik

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7