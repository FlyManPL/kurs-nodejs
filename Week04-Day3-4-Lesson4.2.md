# TYDZIEŃ 4 - DZIEŃ 3-4: Obsługa błędów i edge cases

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Używać try/catch w pętlach
- Obsługiwać finalnie w async
- Implementować timeouty
- Unikać race conditions
- Pisać bezpieczny asynchroniczny kod

## 2. CZAS POTRZEBNY

**45 minut** (15 min teoria + 30 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z lekcji 4.1 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Try/Catch w pętlach

```javascript
// ❌ BŁĄD - break nie wychodzi z pętli
try {
  for (let i = 0; i < 10; i++) {
    if (i === 5) throw new Error('Błąd!');
  }
} catch (err) {
  console.error(err);  // Łapie błąd
}

// ✅ DOBRZE - dla każdej iteracji
for (let i = 0; i < 10; i++) {
  try {
    if (i === 5) throw new Error(`Błąd na ${i}`);
  } catch (err) {
    console.error(err);  // Obsługuje błąd każdej iteracji
  }
}
```

### 4.2 Finally w async

```javascript
async function operation() {
  try {
    // Główna logika
    return await doSomething();
  } catch (err) {
    // Obsługa błędu
    console.error(err);
  } finally {
    // ZAWSZE się wykonuje
    // Cleanup: zamknij połączenia, usuń tymczasowe pliki itp.
    console.log('Czyszczenie zasobów');
  }
}
```

### 4.3 Timeouty i Race Conditions

```javascript
// Promise.race() - zwraca PIERWSZĄ (sukces lub timeout)
async function fetchWithTimeout(promise, timeout) {
  return Promise.race([
    promise,
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error('Timeout!')), timeout)
    )
  ]);
}

// Użycie
const result = await fetchWithTimeout(
  fetchData(),
  5000  // 5 sekund na odpowiedź
);
```

### 4.4 Race Conditions

```
Race Condition = 2+ async operacje modyfikują to samo
i trudno przewidzieć kolejność

Przykład:
  Użytkownik kliknie przycisk 2x szybko
  → 2 async requesty
  → Która odpowiedź będzie ostatnia?
  → Możliwy błąd!
```

## 5. KROK PO KROKU

### Krok 1: Try/Catch w Pętli

**Plik:** `1-try-catch-loop.js`

```javascript
console.log('=== TRY/CATCH W PĘTLI ===\n');

// Symuluj API
async function fetchUser(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id === 3) {
        reject(new Error(`❌ User ${id} not found`));
      } else {
        resolve({ id, name: `User ${id}` });
      }
    }, 500);
  });
}

// ❌ BŁĄD - przerywa całą pętlę
async function bad_approach() {
  console.log('1. ❌ BAD - Break pętli:');
  
  try {
    for (let i = 1; i <= 5; i++) {
      const user = await fetchUser(i);
      console.log(`   ${user.name}`);
    }
  } catch (err) {
    console.log(`   Błąd na ID ${err.message}`);
    console.log('   CAŁA PĘTLA PRZERWANA!\n');
  }
}

// ✅ DOBRZE - obsługuje błąd każdej iteracji
async function good_approach() {
  console.log('2. ✅ GOOD - Try/catch w każdej iteracji:');
  
  for (let i = 1; i <= 5; i++) {
    try {
      const user = await fetchUser(i);
      console.log(`   ✅ ${user.name}`);
    } catch (err) {
      console.log(`   ❌ ${err.message}`);
    }
  }
  console.log();
}

// Uruchom
(async () => {
  await bad_approach();
  await good_approach();
})();
```

**Output:**
```
1. ❌ BAD - Break pętli:
   User 1
   User 2
   Błąd na ID 3: ❌ User 3 not found
   CAŁA PĘTLA PRZERWANA!

2. ✅ GOOD - Try/catch w każdej iteracji:
   ✅ User 1
   ✅ User 2
   ❌ ❌ User 3 not found
   ✅ User 4
   ✅ User 5
```

### Krok 2: Finally - Czyszczenie zasobów

**Plik:** `2-finally-cleanup.js`

```javascript
console.log('=== FINALLY - CZYSZCZENIE ===\n');

// Symuluj połączenie do bazy
let connection = null;

async function connectDB() {
  return new Promise(resolve => {
    setTimeout(() => {
      connection = { connected: true };
      console.log('🔌 Połączenie otwarte');
      resolve();
    }, 500);
  });
}

async function query(sql) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (sql.includes('ERROR')) {
        reject(new Error('Query failed'));
      } else {
        resolve('Query OK');
      }
    }, 500);
  });
}

async function closeDB() {
  return new Promise(resolve => {
    setTimeout(() => {
      connection = null;
      console.log('🔌 Połączenie zamknięte');
      resolve();
    }, 500);
  });
}

// ❌ BEZ finally - połączenie zostaje otwarte!
async function without_finally() {
  console.log('1. ❌ BEZ finally:');
  
  await connectDB();
  
  try {
    const result = await query('SELECT * ERROR');
    console.log(result);
  } catch (err) {
    console.log('   Błąd:', err.message);
    // connection NIE JEST ZAMKNIĘTE!
  }
  
  console.log('   ⚠️  Połączenie NIE zamknięte!\n');
}

// ✅ Z finally - zawsze zamyka
async function with_finally() {
  console.log('2. ✅ Z finally:');
  
  await connectDB();
  
  try {
    const result = await query('SELECT * ERROR');
    console.log(result);
  } catch (err) {
    console.log('   Błąd:', err.message);
  } finally {
    // ZAWSZE się wykonuje!
    await closeDB();
  }
  
  console.log('   ✅ Połączenie zamknięte\n');
}

// Uruchom
(async () => {
  await without_finally();
  // Reset
  connection = null;
  
  await with_finally();
})();
```

**Output:**
```
1. ❌ BEZ finally:
🔌 Połączenie otwarte
   Błąd: Query failed
   ⚠️  Połączenie NIE zamknięte!

2. ✅ Z finally:
🔌 Połączenie otwarte
   Błąd: Query failed
🔌 Połączenie zamknięte
   ✅ Połączenie zamknięte
```

### Krok 3: Timeout - Promise.race()

**Plik:** `3-timeout.js`

```javascript
console.log('=== TIMEOUT - PROMISE.RACE() ===\n');

// Symuluj powolne API
function slowAPI() {
  return new Promise(resolve => {
    setTimeout(() => resolve('✅ Dane z API'), 3000);
  });
}

// Helper: timeout
function timeout(ms) {
  return new Promise((_, reject) =>
    setTimeout(() => reject(new Error(`⏱️  Timeout (${ms}ms)`)), ms)
  );
}

// ❌ BEZ timeout - czeka 3 sekundy
async function without_timeout() {
  console.log('1. ❌ BEZ timeout:');
  console.time('Czekanie');
  
  try {
    const data = await slowAPI();
    console.log('   Wynik:', data);
  } catch (err) {
    console.log('   Błąd:', err.message);
  }
  
  console.timeEnd('Czekanie');
  console.log();
}

// ✅ Z timeout - przerywa po 1 sekundzie
async function with_timeout() {
  console.log('2. ✅ Z timeout (1s):');
  console.time('Czekanie z timeoutem');
  
  try {
    // Promise.race() zwraca pierwszą!
    const data = await Promise.race([
      slowAPI(),
      timeout(1000)
    ]);
    console.log('   Wynik:', data);
  } catch (err) {
    console.log('   Błąd:', err.message);
  }
  
  console.timeEnd('Czekanie z timeoutem');
}

// Uruchom
(async () => {
  await without_timeout();
  await with_timeout();
})();
```

**Output:**
```
1. ❌ BEZ timeout:
   Wynik: ✅ Dane z API
Czekanie: 3002ms

2. ✅ Z timeout (1s):
   Błąd: ⏱️  Timeout (1000ms)
Czekanie z timeoutem: 1001ms
```

### Krok 4: Race Condition - Przedział

**Plik:** `4-race-condition.js`

```javascript
console.log('=== RACE CONDITION ===\n');

let requestCount = 0;

// Symuluj request (każdy różnie szybki)
async function fetchData(id) {
  const requestId = ++requestCount;
  const delay = Math.random() * 2000;
  
  return new Promise(resolve => {
    setTimeout(() => {
      resolve({
        id: requestId,
        data: `Dane dla request #${id}`,
        delay: Math.round(delay)
      });
    }, delay);
  });
}

// ❌ RACE CONDITION - nie wiadomo która odpowiedź będzie ostatnia
async function bad_button_click() {
  console.log('1. ❌ RACE CONDITION - szybkie kliknie:');
  
  let lastResult = null;
  
  // Symuluj szybkie 2 kliknie
  console.log('   Klik 1 - czeka...');
  const p1 = fetchData(1);
  
  console.log('   Klik 2 - czeka...');
  const p2 = fetchData(2);
  
  // Ale która odpowiedź będzie ostatnia?
  const r1 = await p1;
  const r2 = await p2;
  
  lastResult = r2;  // Zakaładamy że to ostatnia
  
  console.log(`   Request #${r1.id} (${r1.delay}ms): ${r1.data}`);
  console.log(`   Request #${r2.id} (${r2.delay}ms): ${r2.data}`);
  console.log(`   ⚠️  Ostatni: #${lastResult.id}`);
  console.log(`   Problem: mogą się przeplatać!\n`);
}

// ✅ ROZWIĄZANIE - Flaga do anulowania
async function good_button_click() {
  console.log('2. ✅ ROZWIĄZANIE - Flaga:');
  
  let latestRequestId = null;
  let result = null;
  
  async function handleClick(clickId) {
    latestRequestId = clickId;
    const data = await fetchData(clickId);
    
    // Jeśli to nie ostatni request - zignoruję
    if (latestRequestId === clickId) {
      result = data;
    }
  }
  
  console.log('   Klik 1...');
  await handleClick(1);
  
  console.log('   Klik 2...');
  await handleClick(2);
  
  console.log(`   ✅ Wynik: Request #${result.id} - ${result.data}`);
}

// Uruchom
(async () => {
  await bad_button_click();
  await good_button_click();
})();
```

## 6. KOD DO SKOPIOWANIA

### Szablon: Bezpieczna Async Pętla

```javascript
async function processArray(items) {
  for (const item of items) {
    try {
      const result = await processItem(item);
      console.log('✅', result);
    } catch (err) {
      console.error('❌', err.message);
      // Kontynuuj pętlę mimo błędu
    }
  }
}
```

### Szablon: Fetch z Timeoutem

```javascript
async function fetchWithTimeout(url, timeoutMs = 5000) {
  try {
    return await Promise.race([
      fetch(url),
      new Promise((_, reject) =>
        setTimeout(() => reject(new Error('Timeout')), timeoutMs)
      )
    ]);
  } catch (err) {
    console.error('Błąd:', err);
    throw err;
  }
}
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Bezpieczna Pętla

Napraw kod aby obsługiwał błędy w każdej iteracji:

```javascript
for (let i = 0; i < 10; i++) {
  const result = await riskyFunction(i);
  console.log(result);
}
```

### Ćwiczenie 2: Timeout Helper

Stwórz helper `withTimeout()` który dodaje timeout do każdej funkcji.

### Ćwiczenie 3: Race Condition

Symuluj szybkie kliknie przycisku i obsługuj race condition.

## 8. CZĘSTE BŁĘDY

### Błąd 1: Finally zamiast Catch

```javascript
// ❌ BŁĄD - Finally NIE obsługuje błędu!
try {
  await riskyFunction();
} finally {
  console.log('Cleanup');
}

// ✅ DOBRZE
try {
  await riskyFunction();
} catch (err) {
  console.error(err);
} finally {
  console.log('Cleanup');
}
```

### Błąd 2: Try/catch tylko na pętli

```javascript
// ❌ BŁĄD - Przerywa całą pętlę
try {
  for (let i = 0; i < 10; i++) {
    await riskyFunction(i);
  }
} catch (err) {
  // Pętla się przerywa!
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

### Błąd 3: Race Condition niezauważony

```javascript
// ❌ BŁĄD - Race condition!
let lastData = null;

button.onclick = async () => {
  const data = await fetchData();
  lastData = data;  // Która będzie ostatnia?
};

// ✅ DOBRZE - Flaga
let latestRequestId = 0;
let lastData = null;

button.onclick = async () => {
  const requestId = ++latestRequestId;
  const data = await fetchData();
  
  if (requestId === latestRequestId) {
    lastData = data;
  }
};
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Try/catch w pętlach - obsługuj błędy każdej iteracji  
✅ Finally - zawsze czyszcz zasoby  
✅ Timeout - Promise.race() dla timeoutów  
✅ Race Conditions - unikaj problemów  
✅ Bezpieczny asynchroniczny kod  

## 10. NASTĘPNA LEKCJA

**Lekcja 4.3: Zaawansowane techniki**
- Promise.all() vs Promise.allSettled()
- Retry logic
- Debounce i throttle

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6