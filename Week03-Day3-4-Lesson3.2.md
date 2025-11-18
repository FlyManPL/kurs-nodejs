# TYDZIEŃ 3 - DZIEŃ 3-4: Callbacki i Callback Hell

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Definiować callback functions
- Pracować z asynchronicznym kodem
- Rozpoznawać "Callback Hell" (zagnieżdzenie)
- Stosować named functions jako rozwiązanie
- Refaktoryzować kod do czystszej postaci

## 2. CZAS POTRZEBNY

**40 minut** (10 min teoria + 30 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z lekcji 3.1 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Czym jest Callback?

Callback = funkcja przekazana jako argument do innej funkcji

```javascript
// Funkcja przyjmuje callback
function process(data, callback) {
  console.log('Przetwarzam:', data);
  
  // Kiedy gotowe - wołaj callback
  callback(data * 2);
}

// Przekaż callback (arrow function)
process(5, (result) => {
  console.log('Wynik:', result);  // 10
});
```

**Przepływ:**
```
process(5, callback)
    │
    ├─ Przetwarzam dane
    │
    └─ callback(10) ← Wołam callback z wynikiem
         │
         └─ console.log('Wynik:', 10)
```

### 4.2 Callback Hell - Problem

```javascript
// ❌ CALLBACK HELL - Pyramid of Doom
fs.readFile('1.txt', (err, d1) => {
  if (err) console.error(err);
  
  fs.readFile('2.txt', (err, d2) => {
    if (err) console.error(err);
    
    fs.readFile('3.txt', (err, d3) => {
      if (err) console.error(err);
      
      fs.readFile('4.txt', (err, d4) => {
        // ← Zagnieżdzenie! Pyramid!
        console.log(d1, d2, d3, d4);
      });
    });
  });
});
```

**Problem:**
1. **Trudny do czytania** - pęka w prawo
2. **Trudny do debugowania** - błędy gdzieś głębok
3. **Trudny do testowania** - zagnieżdzenie przeszkadza
4. **Trudny do edycji** - zmiana struktury boli

```
Callback Hell Flow:
┌─ Callback 1
│  └─ Callback 2
│     └─ Callback 3
│        └─ Callback 4
│           └─ Callback 5
│              └─ Dane wyjściowe
```

### 4.3 Rozwiązania

**Rozwiązanie 1: Named Functions**

```javascript
fs.readFile('1.txt', handleFile1);

function handleFile1(err, data1) {
  if (err) return console.error(err);
  console.log('Plik 1:', data1);
  fs.readFile('2.txt', handleFile2);
}

function handleFile2(err, data2) {
  if (err) return console.error(err);
  console.log('Plik 2:', data2);
  fs.readFile('3.txt', handleFile3);
}

function handleFile3(err, data3) {
  if (err) return console.error(err);
  console.log('Plik 3:', data3);
  console.log('✅ Gotowe');
}
```

**Zaletę:**
- ✅ Czytalne imiona funkcji
- ✅ Łatwe do testowania
- ✅ Brak zagnieżdzenia
- ❌ Wciąż imperatywne (rozkazowe)

## 5. KROK PO KROKU

### Krok 1: Callback - Podstawowy Przykład

**Plik:** `1-callback-basic.js`

```javascript
console.log('=== CALLBACK - PODSTAWY ===\n');

// Funkcja z callback'iem
function add(a, b, callback) {
  console.log(`Dodaję ${a} + ${b}...`);
  
  setTimeout(() => {
    const result = a + b;
    console.log('✅ Obliczenie gotowe');
    callback(result);  // Wołaj callback
  }, 1000);
}

// Użycie
console.log('1. Start');

add(5, 3, (result) => {
  console.log('2. Wynik:', result);
});

console.log('3. Koniec (synchroniczny kod)');
console.log('\nNotice: Punkt 3 wyświetli się PRZED punktem 2!');
```

**Uruchomienie:**
```bash
node 1-callback-basic.js
```

**Output:**
```
=== CALLBACK - PODSTAWY ===

1. Start
3. Koniec (synchroniczny kod)
Dodaję 5 + 3...
✅ Obliczenie gotowe
2. Wynik: 8

Notice: Punkt 3 wyświetli się PRZED punktem 2!
```

### Krok 2: Callback Hell Demo

**Utwórz pliki testowe:**
```bash
echo "Zawartość pliku 1" > file1.txt
echo "Zawartość pliku 2" > file2.txt
echo "Zawartość pliku 3" > file3.txt
```

**Plik:** `2-callback-hell.js`

```javascript
const fs = require('fs');

console.log('=== CALLBACK HELL ❌ ===\n');
console.log('Czytam 3 pliki (zagnieżdżone callbacki)\n');

// ❌ HELL - Pyramid of Doom
fs.readFile('file1.txt', 'utf8', (err, data1) => {
  if (err) {
    console.error('❌ Błąd pliku 1:', err.message);
    return;
  }
  
  console.log('Plik 1 ✅:', data1.slice(0, 20) + '...');
  
  fs.readFile('file2.txt', 'utf8', (err, data2) => {
    if (err) {
      console.error('❌ Błąd pliku 2:', err.message);
      return;
    }
    
    console.log('Plik 2 ✅:', data2.slice(0, 20) + '...');
    
    fs.readFile('file3.txt', 'utf8', (err, data3) => {
      if (err) {
        console.error('❌ Błąd pliku 3:', err.message);
        return;
      }
      
      console.log('Plik 3 ✅:', data3.slice(0, 20) + '...');
      console.log('\n✅ Wszystkie pliki przeczytane!');
      console.log('\n⚠️  PROBLEM: Kod pęka w prawo (Pyramid of Doom)');
      console.log('   Trudny do czytania, debugowania i edycji!');
    });
  });
});
```

**Uruchomienie:**
```bash
node 2-callback-hell.js
```

### Krok 3: Rozwiązanie - Named Functions

**Plik:** `3-callback-named.js`

```javascript
const fs = require('fs');

console.log('=== ROZWIĄZANIE: Named Functions ✅ ===\n');
console.log('Czytam 3 pliki (named functions)\n');

// Inicjacja
fs.readFile('file1.txt', 'utf8', onFile1Read);

// Handler 1
function onFile1Read(err, data1) {
  if (err) {
    console.error('❌ Błąd pliku 1:', err.message);
    return;
  }
  
  console.log('Plik 1 ✅:', data1.slice(0, 20) + '...');
  
  // Następny plik
  fs.readFile('file2.txt', 'utf8', onFile2Read);
}

// Handler 2
function onFile2Read(err, data2) {
  if (err) {
    console.error('❌ Błąd pliku 2:', err.message);
    return;
  }
  
  console.log('Plik 2 ✅:', data2.slice(0, 20) + '...');
  
  // Następny plik
  fs.readFile('file3.txt', 'utf8', onFile3Read);
}

// Handler 3
function onFile3Read(err, data3) {
  if (err) {
    console.error('❌ Błąd pliku 3:', err.message);
    return;
  }
  
  console.log('Plik 3 ✅:', data3.slice(0, 20) + '...');
  console.log('\n✅ Wszystkie pliki przeczytane!');
  console.log('\n✅ ROZWIĄZANIE: Kod jest czysty!');
  console.log('   Czytalne nazwy funkcji, łatwe do debugowania');
}
```

**Uruchomienie:**
```bash
node 3-callback-named.js
```

**Output (taki sam jak Hell, ALE CZYSTY KOD!):**
```
=== ROZWIĄZANIE: Named Functions ✅ ===

Czytam 3 pliki (named functions)

Plik 1 ✅: Zawartość pliku 1...
Plik 2 ✅: Zawartość pliku 2...
Plik 3 ✅: Zawartość pliku 3...

✅ Wszystkie pliki przeczytane!

✅ ROZWIĄZANIE: Kod jest czysty!
   Czytalne nazwy funkcji, łatwe do debugowania
```

### Krok 4: Error-First Callback Convention

**Plik:** `4-error-first-callback.js`

```javascript
console.log('=== ERROR-FIRST CALLBACK CONVENTION ===\n');

// Funkcja zwracająca error-first callback
function readFileErrorFirst(filename, callback) {
  const fs = require('fs');
  
  fs.readFile(filename, 'utf8', (err, data) => {
    // WAŻNE: Błąd ZAWSZE pierwszy!
    callback(err, data);
  });
}

// Użycie
readFileErrorFirst('file1.txt', (err, data) => {
  if (err) {
    console.error('❌ Błąd:', err.message);
    return;
  }
  
  console.log('✅ Przeczytano:', data);
});
```

## 6. KOD DO SKOPIOWANIA

### Szablon: Callback Helper

```javascript
function withCallback(operation, callback) {
  try {
    const result = operation();
    callback(null, result);
  } catch (err) {
    callback(err, null);
  }
}

// Użycie
withCallback(
  () => 5 + 3,
  (err, result) => {
    if (err) console.error(err);
    else console.log('Wynik:', result);
  }
);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Callback Chain

Stwórz callback chain do dodania 3 liczb:

```javascript
function add(a, b, callback) {
  setTimeout(() => {
    callback(a + b);
  }, 500);
}

// add(1, 2, (result1) => {
//   add(result1, 3, (result2) => {
//     console.log('Wynik:', result2);  // 6
//   });
// });
```

### Ćwiczenie 2: Error Handling

Dodaj error handling do Ćwiczenia 1.

### Ćwiczenie 3: Refactor Hell

Weź jakiś kod z Callback Hell i refaktoryzuj na Named Functions.

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie wołania callback

```javascript
// ❌ BŁĄD
function process(data, callback) {
  const result = data * 2;
  // Zapomniałem callback(result)!
}

// ✅ DOBRZE
function process(data, callback) {
  const result = data * 2;
  callback(result);  // Wołam callback!
}
```

### Błąd 2: Sync/Async zamęt

```javascript
// ❌ BŁĄD - myślisz że to synchroniczne
function read(file, callback) {
  fs.readFile(file, (err, data) => {
    callback(data);
  });
}

const result = read('file.txt', r => r);
console.log(result);  // undefined! Asynchroniczne!

// ✅ DOBRZE
read('file.txt', (data) => {
  console.log(data);  // Tutaj jest OK
});
```

### Błąd 3: Multiple callbacks

```javascript
// ❌ BŁĄD
function process(callback1, callback2) {
  // Która wołać? Kiedy?
}

// ✅ DOBRZE - jedna struktura
function process(callback) {
  callback(null, result);  // (err, data)
}
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Callback functions - funkcja jako argument  
✅ Callback Hell - Problem z zagnieżdzeniem  
✅ Named Functions - Rozwiązanie Hell  
✅ Error-First Convention - Standard Node.js  
✅ Praktyczne przykłady FS operacji  

## 10. NASTĘPNA LEKCJA

**Lekcja 3.3: Promisy**
- Struktura Promise
- .then(), .catch(), .finally()
- Łańcuchowanie (lepsze od callbacks!)
- Promise.all() i Promise.race()

---

**Godzina**: 40 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6