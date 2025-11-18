# TYDZIEŃ 1 - DZIEŃ 4-5: Wprowadzenie do Modułów

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Rozumieć system modułów CommonJS
- Używać `require()` do importowania
- Używać `module.exports` do eksportowania
- Tworzyć własne moduły
- Organizować kod w pliki

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode lub edytor tekstu
- Command Prompt
- Folder roboczych (Desktop lub Documents)

## 4. KONCEPCJE DO NAUKI

### 4.1 Co to jest moduł?

**Moduł** = plik JavaScript z kodem do ponownego użytku

```
Bez modułów:
┌────────────────────────────────────────┐
│ app.js - cały kod w jednym pliku       │
│ - 500 linii matematyki                 │
│ - 1000 linii pracy z plikami          │
│ - 2000 linii logiki biznesowej        │
└────────────────────────────────────────┘

Z modułami:
┌────────────┐  ┌─────────────┐  ┌──────────────┐
│  math.js   │  │  files.js   │  │  business.js │
│ - operacje │  │ - I/O       │  │ - logika     │
│ matemat.   │  │ - odczyt    │  │ - rules      │
└────────────┘  └─────────────┘  └──────────────┘
        │             │                  │
        └─────────────┴──────────────────┘
                      │
                  ┌───▼────┐
                  │ app.js │
                  │ (main) │
                  └────────┘
```

### 4.2 System modułów: CommonJS

Node.js używa **CommonJS** (inny niż przeglądarki).

**Przeglądarka:** (ES6 modules)
```javascript
import { func } from './module.js'
```

**Node.js:** (CommonJS)
```javascript
const { func } = require('./module.js')
```

### 4.3 Eksportowanie: module.exports

```javascript
// ===== module.js =====
function add(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

// Eksportuj funkcje
module.exports = {
  add,
  multiply
};

// To jest GŁÓWNE pojęcie!
```

Czym jest `module.exports`?

```
┌─────────────────────────────────────────┐
│ Node.js tworzy dla każdego pliku:      │
│                                         │
│ const module = {                        │
│   exports: {}  ← prawie pusty!          │
│ };                                      │
│                                         │
│ Ty go zapełniasz:                      │
│ module.exports = { add, multiply }     │
│                                         │
│ I eksportujesz do innego pliku!        │
└─────────────────────────────────────────┘
```

### 4.4 Importowanie: require()

```javascript
// ===== app.js =====
const math = require('./module.js');

console.log(math.add(5, 3));          // 8
console.log(math.multiply(5, 3));     // 15
```

**Jak to działa:**

```
1. Node.js czyta: require('./module.js')
2. Szuka pliku: module.js
3. Wykonuje kod w module.js
4. Zwraca module.exports z tego pliku
5. Przypisuje do zmiennej: math
```

### 4.5 Ścieżki do modułów

```javascript
// Bieżący folder
const math = require('./math.js');

// Podfolder
const db = require('./db/database.js');

// Pakiet z npm
const express = require('express');

// Wbudowany moduł
const fs = require('fs');
```

**Reguła:**
- `./` = plik w bieżącym folderze
- `../` = plik w folderze wyżej
- Bez `./` = npm pakiet lub wbudowany moduł

### 4.6 Typy eksportu

**Typ 1: Obiekt z wieloma funkcjami**
```javascript
module.exports = {
  add: (a, b) => a + b,
  sub: (a, b) => a - b
};
```

**Typ 2: Pojedyncza funkcja**
```javascript
module.exports = function(x) {
  return x * 2;
};
```

**Typ 3: Klasa**
```javascript
module.exports = class User {
  constructor(name) {
    this.name = name;
  }
};
```

**Typ 4: Łańcuch**
```javascript
module.exports = {
  func1: () => {},
  func2: () => {}
};
module.exports.func3 = () => {}; // Dodaj potem
```

## 5. KROK PO KROKU

### Projekt: Kalkulator z modułami

**Struktura:**
```
calculator-project/
├── app.js           (główny plik)
├── math.js          (moduł matematyczny)
└── formatter.js     (moduł formatujący)
```

#### Krok 1: Utwórz folder projektu

```bash
# Otwórz Command Prompt
mkdir calculator-project
cd calculator-project
```

#### Krok 2: Utwórz `math.js`

**Plik:** `math.js`

```javascript
// Funkcje matematyczne
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;
const multiply = (a, b) => a * b;
const divide = (a, b) => {
  if (b === 0) {
    throw new Error('Nie można dzielić przez zero!');
  }
  return a / b;
};
const power = (base, exp) => Math.pow(base, exp);
const sqrt = (num) => {
  if (num < 0) {
    throw new Error('Nie można pierwiastkować liczby ujemnej!');
  }
  return Math.sqrt(num);
};

// Eksportuj wszystkie funkcje
module.exports = {
  add,
  subtract,
  multiply,
  divide,
  power,
  sqrt
};
```

#### Krok 3: Utwórz `formatter.js`

**Plik:** `formatter.js`

```javascript
// Funkcje formatujące

// Zaokrąglij do X miejsc po przecinku
const round = (num, decimals = 2) => {
  const factor = Math.pow(10, decimals);
  return Math.round(num * factor) / factor;
};

// Formatuj jako walutę
const currency = (num) => {
  return `${num.toFixed(2)} PLN`;
};

// Formatuj jako procent
const percentage = (num) => {
  return `${round(num)}%`;
};

// Separuj tysiące
const thousands = (num) => {
  return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, ',');
};

// Eksportuj
module.exports = {
  round,
  currency,
  percentage,
  thousands
};
```

#### Krok 4: Utwórz `app.js`

**Plik:** `app.js` (główny plik)

```javascript
// Importuj moduły
const math = require('./math.js');
const formatter = require('./formatter.js');

console.log('╔════════════════════════════╗');
console.log('║   KALKULATOR Z MODUŁAMI    ║');
console.log('╚════════════════════════════╝\n');

// Operacja 1: Dodawanie
console.log('--- Dodawanie ---');
const result1 = math.add(15, 8);
console.log(`15 + 8 = ${result1}`);
console.log(`Zaokrąglone: ${formatter.round(result1)}`);

// Operacja 2: Mnożenie
console.log('\n--- Mnożenie ---');
const result2 = math.multiply(7, 6);
console.log(`7 * 6 = ${result2}`);
console.log(`Jako waluta: ${formatter.currency(result2)}`);

// Operacja 3: Dzielenie
console.log('\n--- Dzielenie ---');
const result3 = math.divide(100, 3);
console.log(`100 / 3 = ${result3}`);
console.log(`Zaokrąglone: ${formatter.round(result3, 1)}`);

// Operacja 4: Potęga
console.log('\n--- Potęga ---');
const result4 = math.power(2, 10);
console.log(`2^10 = ${result4}`);
console.log(`Z separatorem: ${formatter.thousands(result4)}`);

// Operacja 5: Pierwiastek
console.log('\n--- Pierwiastek ---');
const result5 = math.sqrt(144);
console.log(`√144 = ${result5}`);

// Obsługa błędu
console.log('\n--- Testowanie błędów ---');
try {
  math.divide(10, 0);
} catch (error) {
  console.log(`❌ Błąd: ${error.message}`);
}

try {
  math.sqrt(-9);
} catch (error) {
  console.log(`❌ Błąd: ${error.message}`);
}

console.log('\n✅ Kalkulator zakończył pracę!');
```

#### Krok 5: Uruchom

```bash
node app.js
```

**Oczekiwany output:**
```
╔════════════════════════════╗
║   KALKULATOR Z MODUŁAMI    ║
╚════════════════════════════╝

--- Dodawanie ---
15 + 8 = 23
Zaokrąglone: 23

--- Mnożenie ---
7 * 6 = 42
Jako waluta: 42.00 PLN

--- Dzielenie ---
100 / 3 = 33.33333333333333
Zaokrąglone: 33.3

--- Potęga ---
2^10 = 1024
Z separatorem: 1,024

--- Pierwiastek ---
√144 = 12

--- Testowanie błędów ---
❌ Błąd: Nie można dzielić przez zero!
❌ Błąd: Nie można pierwiastkować liczby ujemnej!

✅ Kalkulator zakończył pracę!
```

## 6. KOD DO SKOPIOWANIA

### Szybki szablon modułu

```javascript
// ===== mymodule.js =====
function funkcja1() {
  return 'Wynik 1';
}

function funkcja2() {
  return 'Wynik 2';
}

module.exports = {
  funkcja1,
  funkcja2
};
```

```javascript
// ===== app.js =====
const mymodule = require('./mymodule.js');

console.log(mymodule.funkcja1());
console.log(mymodule.funkcja2());
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Moduł do konwersji

Utwórz `convert.js`:

```javascript
module.exports = {
  kmToMiles: (km) => km * 0.621371,
  milesToKm: (miles) => miles / 0.621371,
  kgToLbs: (kg) => kg * 2.20462,
  lbsToKg: (lbs) => lbs / 2.20462
};
```

Testuj w `app.js`.

### Ćwiczenie 2: Moduł do pracy ze stringami

Utwórz `strings.js`:

```javascript
module.exports = {
  uppercase: (str) => str.toUpperCase(),
  lowercase: (str) => str.toLowerCase(),
  reverse: (str) => str.split('').reverse().join(''),
  capitalize: (str) => str[0].toUpperCase() + str.slice(1)
};
```

### Ćwiczenie 3: Moduł z klasą

Utwórz `person.js`:

```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    return `Cześć! Jestem ${this.name}.`;
  }

  getAge() {
    return `Mam ${this.age} lat.`;
  }
}

module.exports = Person;
```

Testuj:
```javascript
const Person = require('./person.js');
const person = new Person('Alice', 25);
console.log(person.greet());
console.log(person.getAge());
```

## 8. CZĘSTE BŁĘDY

### Błąd 1: "Cannot find module"

```
Error: Cannot find module './math.js'
```

**Przyczyna:** Plik nie istnieje lub złą ścieżka

**Rozwiązanie:**
```bash
# Sprawdź czy plik istnieje
dir

# Sprawdź czy się nie pomyliłeś
# './math.js' ← musi być DOKŁADNIE tak
```

### Błąd 2: Zapomnienie `module.exports`

```javascript
// ❌ BŁĄD
function add(a, b) {
  return a + b;
}
// Zapomniano: module.exports!

// ✅ DOBRZE
function add(a, b) {
  return a + b;
}
module.exports = { add };
```

### Błąd 3: Pomyłka z rozszerzeniem

```javascript
// ❌ BŁĄD
const math = require('./math');  // Czasem działa!

// ✅ DOBRZE
const math = require('./math.js');  // Zawsze działa!
```

### Błąd 4: Błędy w module wpływają na cały projekt

```javascript
// Jeśli math.js ma błąd:
throw new Error('Coś poszło nie tak');

// CAŁY app.js się zatrzymuje!
// Rozwiązanie: użyj try/catch
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ System modułów CommonJS  
✅ `require()` do importowania modułów  
✅ `module.exports` do eksportowania  
✅ Tworzy własne moduły  
✅ Organizujesz kod w pliki  
✅ Praktykę z kalkulatorem  

## 10. NASTĘPNA LEKCJA

**Lekcja 1.4: Sesja praktyczna - Projekt**
- Stworzysz większy projekt z modułami
- Będziesz pracować z plikami JSON
- Zintegrujesz wszystko razem

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Za 2-3 dni