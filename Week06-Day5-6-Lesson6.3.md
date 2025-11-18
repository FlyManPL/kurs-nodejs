# TYDZIEŃ 6 - DZIEŃ 5-6: Publikowanie własnych pakietów

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Przygotować pakiet do publikacji
- Opublikować pakiet na npm
- Zarządzać wersjami pakietu
- Pisać dokumentację (README)
- Pracować z licencjami

## 2. CZAS POTRZEBNY

**50 minut** (15 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Command Prompt/Terminal
- Konto na npmjs.com (FREE) ✅
- Git zainstalowany ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Struktura pakietu

```
my-package/
├── src/
│   └── index.js          ← Main code
├── test/
│   └── index.test.js     ← Tests
├── package.json          ← WAŻNE!
├── package-lock.json
├── README.md             ← Dokumentacja
├── LICENSE               ← Licencja
└── .npmignore           ← Co nie publikować
```

### 4.2 package.json pola do publikacji

```json
{
  "name": "@username/my-package",
  "version": "1.0.0",
  "description": "Opis pakietu",
  "main": "src/index.js",
  "repository": {
    "type": "git",
    "url": "https://github.com/username/my-package"
  },
  "keywords": ["util", "helper", "npm"],
  "author": "Your Name <your@email.com>",
  "license": "MIT",
  "files": ["src/"],
  "homepage": "https://github.com/username/my-package#readme"
}
```

### 4.3 Licencje - Najpopularniejsze

```
MIT     - Najpopularniejsza, pozwala na wszystko
Apache  - Wymaga ujawnienia zmian
GPL     - Wymaga udostępnienia source code
BSD     - Podobna do MIT
ISC     - Proste, pozwala na wszystko
```

### 4.4 Semantic Versioning

```
1.2.3
│ │ │
│ │ └─ PATCH (1.2.3 → 1.2.4) - Bug fixes
│ └─── MINOR (1.2.3 → 1.3.0) - New features
└───── MAJOR (1.2.3 → 2.0.0) - Breaking changes

Reguły:
- Zawsze publikuj ze wznowieniem wersji
- Nie wolno zmieniać już opublikowanej wersji
- Pre-release: 1.0.0-alpha, 1.0.0-beta
```

## 5. KROK PO KROKU

### Projekt: String Utilities Package

**Cel:** Opublikować prosty pakiet z funkcjami do pracy ze stringami

### Krok 1: Przygotuj folder

```bash
# Stwórz folder
mkdir string-utils
cd string-utils

# Inicjalizuj npm
npm init

# Odpowiedz na pytania:
# name: string-utils  (lub @yourname/string-utils dla scoped)
# version: 1.0.0
# description: Useful string utility functions
# entry point: src/index.js
# test command: mocha
# author: Your Name
# license: MIT
```

### Krok 2: Stwórz strukturę

```bash
# Utwórz foldery
mkdir src
mkdir test

# Stwórz pliki
type nul > src/index.js     # Windows
touch src/index.js           # Linux
```

### Krok 3: Napisz kod

**Plik: `src/index.js`**

```javascript
/**
 * Capitalize first letter
 * @param {string} str - Input string
 * @returns {string} Capitalized string
 */
function capitalize(str) {
  if (typeof str !== 'string') {
    throw new Error('Input must be a string');
  }
  return str.charAt(0).toUpperCase() + str.slice(1);
}

/**
 * Reverse string
 * @param {string} str - Input string
 * @returns {string} Reversed string
 */
function reverse(str) {
  if (typeof str !== 'string') {
    throw new Error('Input must be a string');
  }
  return str.split('').reverse().join('');
}

/**
 * Repeat string n times
 * @param {string} str - Input string
 * @param {number} n - Number of times to repeat
 * @returns {string} Repeated string
 */
function repeat(str, n) {
  if (typeof str !== 'string' || typeof n !== 'number') {
    throw new Error('Invalid input');
  }
  return str.repeat(Math.max(0, n));
}

module.exports = {
  capitalize,
  reverse,
  repeat
};
```

### Krok 4: Stwórz dokumentację

**Plik: `README.md`**

```markdown
# string-utils

Useful string utility functions for Node.js

## Installation

```bash
npm install string-utils
```

## Usage

```javascript
const { capitalize, reverse, repeat } = require('string-utils');

console.log(capitalize('hello'));      // 'Hello'
console.log(reverse('hello'));         // 'olleh'
console.log(repeat('ab', 3));          // 'ababab'
```

## API

### capitalize(str)
Capitalize first letter of string.

**Arguments:**
- `str` (string) - Input string

**Returns:** (string) - Capitalized string

### reverse(str)
Reverse a string.

**Arguments:**
- `str` (string) - Input string

**Returns:** (string) - Reversed string

### repeat(str, n)
Repeat string n times.

**Arguments:**
- `str` (string) - Input string
- `n` (number) - Number of times

**Returns:** (string) - Repeated string

## License

MIT
```

### Krok 5: Stwórz LICENSE

**Plik: `LICENSE` (MIT)**

```
MIT License

Copyright (c) 2025 Your Name

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Krok 6: Konfiguruj package.json

**Zaktualizuj package.json:**

```json
{
  "name": "string-utils-demo",
  "version": "1.0.0",
  "description": "Useful string utility functions for Node.js",
  "main": "src/index.js",
  "scripts": {
    "test": "mocha",
    "prepare": "npm test"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/yourname/string-utils"
  },
  "keywords": ["string", "util", "utilities"],
  "author": "Your Name <your@email.com>",
  "license": "MIT",
  "files": ["src/"],
  "homepage": "https://github.com/yourname/string-utils#readme",
  "bugs": {
    "url": "https://github.com/yourname/string-utils/issues"
  }
}
```

### Krok 7: Stwórz .npmignore

**Plik: `.npmignore`**

```
test/
*.test.js
.git
.gitignore
.env
.editorconfig
.eslintrc
yarn.lock
```

### Krok 8: Git setup

```bash
# Inicjalizuj git
git init

# Dodaj pliki
git add .

# Commit
git commit -m "Initial release v1.0.0"

# Tag (dla wersji)
git tag v1.0.0

# Nie push (nie mamy repo na GitHub!)
```

### Krok 9: Login do npm

```bash
# Zaloguj się
npm login

# Poprosi o:
# Username: your-npm-username
# Password: your-npm-password
# Email: your@email.com

# Verify
npm whoami
# output: your-npm-username
```

### Krok 10: Publikuj!

```bash
# Opublikuj
npm publish

# Output:
# npm notice
# npm notice package: string-utils-demo@1.0.0
# npm notice === Tarball Contents ===
# npm notice 123B  package.json
# npm notice 456B  README.md
# npm notice 789B  LICENSE
# npm notice 1.2kB src/index.js
# npm notice === Tarball Details ===
# npm notice name:          string-utils-demo
# npm notice version:       1.0.0
# npm notice filename:      string-utils-demo-1.0.0.tgz
# npm notice filesize:      1.5 kB
# npm notice integrity:     sha512-xxxxx
# npm notice shasum:        xxxxx
# npm notice tarball:       https://registry.npmjs.org/string-utils-demo/-/string-utils-demo-1.0.0.tgz
# npm notice published:     Mon Nov 17 2025 23:00:00 GMT

# 🎉 SUKCES!
```

### Krok 11: Testuj publikację

```bash
# Zainstaluj twój pakiet gdzieś indziej
mkdir test-project
cd test-project
npm init -y
npm install string-utils-demo

# Użyj
node -e "const su = require('string-utils-demo'); console.log(su.capitalize('hello'))"
# Output: Hello
```

### Krok 12: Update wersji

```bash
# W swoim pakiecie

# 1. Zmień wersję w package.json
# "version": "1.0.1"

# 2. Zmień kod
# (edytuj src/index.js)

# 3. Git
git add .
git commit -m "Fix bug in capitalize"
git tag v1.0.1

# 4. Publikuj
npm publish

# 5. Inni mogą teraz instalować:
npm install string-utils-demo@1.0.1
# lub
npm install string-utils-demo@latest  # najnowsza
```

## 6. KOD DO SKOPIOWANIA

### Kompletny package.json - Template

```json
{
  "name": "my-amazing-package",
  "version": "1.0.0",
  "description": "Amazing utility package",
  "main": "src/index.js",
  "types": "src/index.d.ts",
  "scripts": {
    "test": "mocha",
    "prepublishOnly": "npm test"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/username/my-amazing-package"
  },
  "keywords": ["utility", "helper"],
  "author": "Your Name <email@example.com>",
  "license": "MIT",
  "files": ["src/", "dist/"],
  "engines": {
    "node": ">=14.0.0"
  },
  "homepage": "https://github.com/username/my-amazing-package#readme",
  "bugs": {
    "url": "https://github.com/username/my-amazing-package/issues"
  }
}
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Stwórz prosty pakiet

1. Stwórz folder z npm
2. Napiszcode z 1-2 funkcjami
3. Stwórz README.md
4. Stwórz LICENSE

### Ćwiczenie 2: Publikuj (testowo)

Jeśli masz konto npm, publikuj!

### Ćwiczenie 3: Update wersji

Zmień kod, bump wersję (1.0.0 → 1.0.1), publikuj.

## 8. CZĘSTE BŁĘDY

### Błąd 1: Nazwa pakietu już zajęta

```bash
# ❌ BŁĄD
npm publish
# error 403 403 Forbidden
# Name is taken

# ✅ DOBRZE - Zmień nazwę lub użyj @scope
"name": "@yourname/my-package"
```

### Błąd 2: Nie zalogowany

```bash
# ❌ BŁĄD
npm publish
# error 403 Forbidden

# ✅ DOBRZE
npm login
npm whoami
npm publish
```

### Błąd 3: Zła wersja

```bash
# ❌ BŁĄD - Publikujesz 1.0.0 drugi raz
npm publish
# You cannot publish over the previously published version 1.0.0

# ✅ DOBRZE - Bump wersję
npm version patch  # 1.0.0 → 1.0.1
npm publish
```

### Błąd 4: Brakujący kod

```bash
# ❌ BŁĄD
# package.json: "main": "src/index.js"
# Ale src/index.js nie istnieje!

# ✅ DOBRZE
# Sprawdź wszystkie pliki istnieją
# Użyj "files" w package.json
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Struktura pakietu  
✅ package.json - pola do publikacji  
✅ README.md - dokumentacja  
✅ LICENSE - licencje  
✅ npm publish - publikowanie  
✅ npm version - update wersji  

## 10. NASTĘPNA LEKCJA

**Lekcja 6.4: Sesja praktyczna**
- Publikacja testowego pakietu (lub private registry)
- Dokumentacja (README, examples)
- Zarządzanie wersją

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7