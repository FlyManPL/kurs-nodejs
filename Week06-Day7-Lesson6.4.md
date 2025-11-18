# TYDZIEŃ 6 - DZIEŃ 7: Sesja praktyczna - NPM master

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Pracować z lock files w zespołach
- Konfigurować .npmrc i registry
- Publikować własne pakiety
- Zarządzać wersjami i dependencjami
- Opublikować professional pakiet

## 2. CZAS POTRZEBNY

**55 minut** (50 min kodowanie + 5 min publikacja)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Command Prompt/Terminal
- Konto na npmjs.com (FREE) ✅
- Git zainstalowany ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Professional Package Lifecycle

```
1. Stworzenie (npm init)
2. Kodowanie (src/)
3. Testowanie (test/)
4. Dokumentacja (README)
5. Konfiguracja (.npmrc, package.json)
6. Publikacja (npm publish)
7. Maintenance (npm version, npm update)
```

### 4.2 Quality Checklist

```
✅ package.json - kompletny
✅ README.md - dokumentacja
✅ LICENSE - MIT/Apache/itp
✅ .npmignore - schowaj test/
✅ src/ - kod bez błędów
✅ .gitignore - node_modules/
✅ Git commits - opisane
```

## 5. KROK PO KROKU

### Projekt: Math Utilities Package

**Cel:** Opublikować professional math utility package z dokumentacją

### Krok 1: Setup

```bash
# Stwórz folder
mkdir math-utils
cd math-utils

# Git
git init

# npm
npm init -y

# Struktura
mkdir src
mkdir test
mkdir docs
```

### Krok 2: package.json - Complete

**Plik: `package.json`**

```json
{
  "name": "math-utils-pkg",
  "version": "1.0.0",
  "description": "Mathematical utility functions for JavaScript",
  "main": "src/index.js",
  "types": "src/index.d.ts",
  "scripts": {
    "test": "node test/test.js",
    "prepublishOnly": "npm run test",
    "version": "git add -A src",
    "postversion": "git push && git push --tags"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/yourname/math-utils-pkg"
  },
  "keywords": [
    "math",
    "utilities",
    "calculations",
    "algebra"
  ],
  "author": "Your Name <your.email@example.com>",
  "license": "MIT",
  "files": [
    "src/",
    "README.md",
    "LICENSE"
  ],
  "engines": {
    "node": ">=14.0.0"
  },
  "homepage": "https://github.com/yourname/math-utils-pkg#readme",
  "bugs": {
    "url": "https://github.com/yourname/math-utils-pkg/issues"
  },
  "funding": {
    "type": "individual",
    "url": "https://github.com/sponsors/yourname"
  }
}
```

### Krok 3: Źródło

**Plik: `src/index.js`**

```javascript
/**
 * Math Utilities Library
 * Professional mathematical functions
 */

/**
 * Add two numbers
 * @param {number} a - First number
 * @param {number} b - Second number
 * @returns {number} Sum
 */
function add(a, b) {
  if (typeof a !== 'number' || typeof b !== 'number') {
    throw new TypeError('Both arguments must be numbers');
  }
  return a + b;
}

/**
 * Subtract two numbers
 * @param {number} a - First number
 * @param {number} b - Second number
 * @returns {number} Difference
 */
function subtract(a, b) {
  if (typeof a !== 'number' || typeof b !== 'number') {
    throw new TypeError('Both arguments must be numbers');
  }
  return a - b;
}

/**
 * Multiply two numbers
 * @param {number} a - First number
 * @param {number} b - Second number
 * @returns {number} Product
 */
function multiply(a, b) {
  if (typeof a !== 'number' || typeof b !== 'number') {
    throw new TypeError('Both arguments must be numbers');
  }
  return a * b;
}

/**
 * Divide two numbers
 * @param {number} a - Dividend
 * @param {number} b - Divisor
 * @returns {number} Quotient
 */
function divide(a, b) {
  if (typeof a !== 'number' || typeof b !== 'number') {
    throw new TypeError('Both arguments must be numbers');
  }
  if (b === 0) {
    throw new Error('Division by zero');
  }
  return a / b;
}

/**
 * Calculate square root
 * @param {number} n - Number
 * @returns {number} Square root
 */
function sqrt(n) {
  if (typeof n !== 'number') {
    throw new TypeError('Argument must be a number');
  }
  if (n < 0) {
    throw new Error('Cannot calculate square root of negative number');
  }
  return Math.sqrt(n);
}

/**
 * Calculate power
 * @param {number} base - Base
 * @param {number} exponent - Exponent
 * @returns {number} Result
 */
function power(base, exponent) {
  if (typeof base !== 'number' || typeof exponent !== 'number') {
    throw new TypeError('Both arguments must be numbers');
  }
  return Math.pow(base, exponent);
}

/**
 * Calculate average of array
 * @param {number[]} arr - Array of numbers
 * @returns {number} Average
 */
function average(arr) {
  if (!Array.isArray(arr) || arr.length === 0) {
    throw new Error('Array must not be empty');
  }
  const sum = arr.reduce((a, b) => a + b, 0);
  return sum / arr.length;
}

/**
 * Find maximum in array
 * @param {number[]} arr - Array of numbers
 * @returns {number} Maximum
 */
function max(arr) {
  if (!Array.isArray(arr) || arr.length === 0) {
    throw new Error('Array must not be empty');
  }
  return Math.max(...arr);
}

/**
 * Find minimum in array
 * @param {number[]} arr - Array of numbers
 * @returns {number} Minimum
 */
function min(arr) {
  if (!Array.isArray(arr) || arr.length === 0) {
    throw new Error('Array must not be empty');
  }
  return Math.min(...arr);
}

module.exports = {
  add,
  subtract,
  multiply,
  divide,
  sqrt,
  power,
  average,
  max,
  min
};
```

### Krok 4: Testy

**Plik: `test/test.js`**

```javascript
const math = require('../src/index.js');
const assert = require('assert');

console.log('Testing math-utils...\n');

try {
  // Test add
  assert.strictEqual(math.add(2, 3), 5);
  console.log('✅ add(2, 3) = 5');

  // Test subtract
  assert.strictEqual(math.subtract(5, 3), 2);
  console.log('✅ subtract(5, 3) = 2');

  // Test multiply
  assert.strictEqual(math.multiply(4, 5), 20);
  console.log('✅ multiply(4, 5) = 20');

  // Test divide
  assert.strictEqual(math.divide(10, 2), 5);
  console.log('✅ divide(10, 2) = 5');

  // Test sqrt
  assert.strictEqual(math.sqrt(16), 4);
  console.log('✅ sqrt(16) = 4');

  // Test power
  assert.strictEqual(math.power(2, 3), 8);
  console.log('✅ power(2, 3) = 8');

  // Test average
  assert.strictEqual(math.average([2, 4, 6]), 4);
  console.log('✅ average([2, 4, 6]) = 4');

  // Test max
  assert.strictEqual(math.max([1, 5, 3]), 5);
  console.log('✅ max([1, 5, 3]) = 5');

  // Test min
  assert.strictEqual(math.min([5, 2, 8]), 2);
  console.log('✅ min([5, 2, 8]) = 2');

  console.log('\n✅ ALL TESTS PASSED!');
} catch (err) {
  console.error('\n❌ TEST FAILED:', err.message);
  process.exit(1);
}
```

### Krok 5: Dokumentacja

**Plik: `README.md`**

```markdown
# math-utils

Professional mathematical utility functions for Node.js

[![npm version](https://badge.fury.io/js/math-utils-pkg.svg)](https://badge.fury.io/js/math-utils-pkg)

## Installation

```bash
npm install math-utils-pkg
```

## Quick Start

```javascript
const math = require('math-utils-pkg');

console.log(math.add(5, 3));        // 8
console.log(math.multiply(4, 7));   // 28
console.log(math.average([2, 4, 6])); // 4
```

## API Reference

### Basic Operations

#### add(a, b)
Add two numbers.

```javascript
math.add(2, 3)  // Returns 5
```

#### subtract(a, b)
Subtract two numbers.

```javascript
math.subtract(5, 3)  // Returns 2
```

#### multiply(a, b)
Multiply two numbers.

```javascript
math.multiply(4, 5)  // Returns 20
```

#### divide(a, b)
Divide two numbers.

```javascript
math.divide(10, 2)  // Returns 5
```

### Advanced Operations

#### sqrt(n)
Calculate square root.

```javascript
math.sqrt(16)  // Returns 4
```

#### power(base, exponent)
Calculate power.

```javascript
math.power(2, 3)  // Returns 8
```

#### average(arr)
Calculate average of array.

```javascript
math.average([2, 4, 6])  // Returns 4
```

#### max(arr)
Find maximum in array.

```javascript
math.max([1, 5, 3])  // Returns 5
```

#### min(arr)
Find minimum in array.

```javascript
math.min([5, 2, 8])  // Returns 2
```

## Error Handling

All functions include validation and error handling:

```javascript
try {
  math.divide(10, 0);  // Throws: Division by zero
} catch (err) {
  console.error(err.message);
}
```

## Testing

```bash
npm test
```

## License

MIT - See LICENSE file

## Author

Your Name <your@email.com>

## Contributing

Pull requests welcome!

## Changelog

### 1.0.0 (2025-11-17)
- Initial release
- Basic math operations
- Array utilities
```

### Krok 6: Licencja

**Plik: `LICENSE`** (copy from Krok 5 lekcji 6.3)

### Krok 7: .npmignore

**Plik: `.npmignore`**

```
test/
*.test.js
docs/
.git
.gitignore
node_modules/
.DS_Store
.env
.editorconfig
.eslintrc.json
.prettierrc
*.log
yarn.lock
```

### Krok 8: .gitignore

**Plik: `.gitignore`**

```
node_modules/
.env
.DS_Store
*.log
npm-debug.log*
.idea/
.vscode/
```

### Krok 9: Git setup

```bash
# Dodaj wszystkie pliki
git add .

# Commit
git commit -m "Initial release v1.0.0"

# Tag wersji
git tag -a v1.0.0 -m "Release version 1.0.0"

# Sprawdź status
git log --oneline
git tag -l
```

### Krok 10: Testuj lokalnie

```bash
# Uruchom testy
npm test

# Output:
# Testing math-utils...
# ✅ add(2, 3) = 5
# ✅ subtract(5, 3) = 2
# ... itd
# ✅ ALL TESTS PASSED!
```

### Krok 11: Login i publikuj

```bash
# Login (jeśli trzeba)
npm login

# Sprawdź
npm whoami

# Publikuj!
npm publish

# Śledzenie:
npm info math-utils-pkg

# Zainstaluj twój pakiet
mkdir test-app
cd test-app
npm init -y
npm install math-utils-pkg

# Użyj
node -e "const m = require('math-utils-pkg'); console.log(m.add(5, 3))"
# Output: 8
```

### Krok 12: Update

```bash
# W folderze math-utils

# Dodaj nową funkcję
# (edytuj src/index.js)

# Bump version (PATCH)
npm version patch
# 1.0.0 → 1.0.1

# Publikuj
npm publish

# Teraz inne projekty mogą
npm install math-utils-pkg@1.0.1
# lub
npm update math-utils-pkg  # na najnowszą
```

## 6. KOD DO SKOPIOWANIA

Wszystkie kody znajdują się wyżej.

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Publikuj swój pakiet

Wykonaj kroki 1-11, publikuj na npm.

### Ćwiczenie 2: Zarządzaj wersjami

Zmień kod, bump patch/minor/major, publikuj nową wersję.

### Ćwiczenie 3: Konfiguracja .npmrc

Ustaw .npmrc w projekcie z autorami.

## 8. CZĘSTE BŁĘDY

### Błąd 1: Testy nie przechodzą

```bash
# ❌ BŁĄD
npm publish
# prepublishOnly failed

# ✅ DOBRZE
npm test
# Napraw błędy
npm publish
```

### Błąd 2: Brakuje pola w package.json

```json
// ❌ BŁĄD
{
  "name": "math-utils"
  // Brak version!
}

// ✅ DOBRZE
{
  "name": "math-utils",
  "version": "1.0.0"
  // Wszystkie pola
}
```

## 9. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 6:

**Lekcja 6.1:**
✅ package-lock.json
✅ npm ci vs npm install
✅ Lock files w zespołach

**Lekcja 6.2:**
✅ .npmrc konfiguracja
✅ Registry
✅ Autentykacja

**Lekcja 6.3:**
✅ Publikowanie pakietów
✅ README i LICENSE
✅ Semantic versioning

**Lekcja 6.4 (dzisiaj):**
✅ Professional package
✅ Testy i dokumentacja
✅ Publikacja na npm

## 10. NASTĘPNA LEKCJA

**TYDZIEŃ 7: Express.js Basics**

Lekcja 7.1: Podstawy Express
- Instalacja Express
- Tworzenie serwera
- Metody HTTP
- Route handlers

---

**Godzina**: 55 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 6 - NPM MASTERY COMPLETE!

---

**Gratulacje! Opanowałeś zaawansowane NPM!** 🎉