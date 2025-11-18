# TYDZIEŃ 5 - DZIEŃ 1-2: Inicjalizacja projektu z npm init

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Uruchamiać `npm init` i `npm init -y`
- Rozumieć strukturę `package.json`
- Tworzyć nowy projekt Node.js
- Konfigurować pola: name, version, main, description
- Pracować z semantycznym wersjonowaniem

## 2. CZAS POTRZEBNY

**35 minut** (10 min teoria + 25 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Command Prompt/Terminal
- Wiedza z Tygodni 1-4 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Package.json - Plik konfiguracyjny projektu

```javascript
{
  "name": "moja-aplikacja",
  "version": "1.0.0",
  "description": "Opis mojego projektu",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js"
  },
  "keywords": ["node", "npm", "javascript"],
  "author": "Twoje Imię",
  "license": "MIT",
  "dependencies": {},
  "devDependencies": {}
}
```

**Pola:**
- `name` - nazwa projektu (mały przypadek, brak spacji)
- `version` - wersja (semantyczne wersjonowanie)
- `description` - opis projektu
- `main` - główny plik (entry point)
- `scripts` - skrypty npm do uruchamiania
- `author` - autor projektu
- `license` - licencja (MIT, Apache 2.0, itp)
- `dependencies` - pakiety produkcyjne
- `devDependencies` - pakiety tylko dla developmentu

### 4.2 Semantyczne Wersjonowanie (Semver)

```
MAJOR.MINOR.PATCH
   1    2     3

1.2.3 = moja aplikacja w wersji 1.2.3

Zmiana MAJOR (1 → 2): Duże zmiany, niekompatybilne API
Zmiana MINOR (1.2 → 1.3): Nowe funkcjonalności, wstecz kompatybilne
Zmiana PATCH (1.2.3 → 1.2.4): Bug fixes

Przykłady:
1.0.0 - Pierwsza wersja
1.1.0 - Dodana nowa funkcjonalność
1.1.1 - Bug fix
2.0.0 - Zmiana API (niekompatybilne)
```

### 4.3 npm init - Interaktywny vs Auto

```bash
# Interaktywny - pyta o każde pole
npm init

# Auto - użyj domyślnych wartości
npm init -y
```

**Domyślne wartości:**
```bash
name: (folder-name)
version: (1.0.0)
description: ""
entry point: (index.js)
test command: ""
git repository: ""
keywords: ""
author: ""
license: (ISC)
```

## 5. KROK PO KROKU

### Krok 1: Tworzenie nowego projektu

**W Command Prompt:**

```bash
# 1. Stwórz folder projektu
mkdir my-first-npm-project
cd my-first-npm-project

# 2. Wyświetl zawartość (powinien być pusty)
dir

# 3. Inicjalizuj npm
npm init
```

**Output:**

```
This utility will walk you through creating a package.json file.

package name: (my-first-npm-project) 
```

### Krok 2: Wypełnianie formularza npm init

Gdy pojawi się prompt, wpisz:

```bash
package name: hello-npm
version: (1.0.0) 1.0.0
description: Mój pierwszy projekt z npm
entry point: (index.js) index.js
test command: 
git repository: 
keywords: node,npm,javascript
author: Twoje Imię
license: (ISC) MIT
```

**Output na końcu:**

```json
{
  "name": "hello-npm",
  "version": "1.0.0",
  "description": "Mój pierwszy projekt z npm",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": ["node", "npm", "javascript"],
  "author": "Twoje Imię",
  "license": "MIT"
}

Is this OK? (yes) yes
```

### Krok 3: Weryfikacja package.json

```bash
# Wyświetl plik
type package.json

# Lub otwórz w VSCode
code .
```

**Zawartość pliku `package.json`:**

```json
{
  "name": "hello-npm",
  "version": "1.0.0",
  "description": "Mój pierwszy projekt z npm",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [
    "node",
    "npm",
    "javascript"
  ],
  "author": "Twoje Imię",
  "license": "MIT"
}
```

### Krok 4: Szybka inicjalizacja z npm init -y

```bash
# Stwórz nowy folder
mkdir quick-project
cd quick-project

# Szybka inicjalizacja (bez pytań)
npm init -y
```

**Output:**

```
Wrote to C:\Users\...\quick-project\package.json:

{
  "name": "quick-project",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

### Krok 5: Edycja package.json

**Otwórz plik w VSCode i zmień:**

```json
{
  "name": "quick-project",
  "version": "1.0.0",
  "description": "Szybko stworzony projekt",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node index.js",
    "dev": "node --watch index.js"
  },
  "keywords": ["node", "project"],
  "author": "Twoje Imię",
  "license": "MIT"
}
```

### Krok 6: Stwórz plik index.js

**Plik: `index.js`**

```javascript
console.log('👋 Witaj w moim projekcie NPM!');
console.log(`Wersja: ${require('./package.json').version}`);
console.log(`Opis: ${require('./package.json').description}`);
```

### Krok 7: Uruchomienie skryptu

```bash
# Uruchom npm start
npm start

# Output:
# 👋 Witaj w moim projekcie NPM!
# Wersja: 1.0.0
# Opis: Szybko stworzony projekt
```

## 6. KOD DO SKOPIOWANIA

### Szablon package.json

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "description": "Opis aplikacji",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js",
    "test": "echo \"Error: no test specified\""
  },
  "keywords": ["node", "npm"],
  "author": "Twoje Imię",
  "license": "MIT"
}
```

### Szybki start (index.js)

```javascript
// Przeczytaj package.json
const pkg = require('./package.json');

console.log(`📦 ${pkg.name} v${pkg.version}`);
console.log(`📝 ${pkg.description}`);
console.log('✅ Aplikacja uruchomiona!');
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Stwórz 3 projekty

Stwórz 3 projekty z różnymi `npm init`:
1. `hello-world` - z `npm init`
2. `quick-app` - z `npm init -y`
3. `my-tool` - z ręcznym edytowaniem package.json

### Ćwiczenie 2: Zmień wersję

W jednym projekcie zmień wersję z 1.0.0 na:
- 1.0.1 (patch - bug fix)
- 1.1.0 (minor - nowa funkcjonalność)
- 2.0.0 (major - duża zmiana)

### Ćwiczenie 3: Dodaj skrypty

Dodaj do package.json:
```json
"scripts": {
  "start": "node index.js",
  "dev": "node --watch index.js",
  "hello": "echo Hello World"
}
```

Uruchom: `npm run hello`

## 8. CZĘSTE BŁĘDY

### Błąd 1: Nazwa z spacjami

```bash
# ❌ BŁĄD
npm init
# package name: moja aplikacja  ← Spacje!

# ✅ DOBRZE
# package name: moja-aplikacja  ← Myślnik zamiast spacji
```

### Błąd 2: Zła wersja

```json
// ❌ BŁĄD
"version": "1.0"        // Brak trzeciej liczby

// ✅ DOBRZE
"version": "1.0.0"      // MAJOR.MINOR.PATCH
```

### Błąd 3: Brakujący entry point

```json
// ❌ BŁĄD
"main": "app.js"        // Ale app.js nie istnieje!

// ✅ DOBRZE
"main": "index.js"      // I plik istnieje
```

### Błąd 4: ISC zamiast MIT

```bash
# ❌ BŁĄD (domyślnie ISC)
license: (ISC) ISC

# ✅ DOBRZE (zmień na coś bardziej znanego)
license: (ISC) MIT
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ npm init - tworzenie package.json  
✅ npm init -y - szybka inicjalizacja  
✅ Struktura package.json  
✅ Semantyczne wersjonowanie (semver)  
✅ Pola: name, version, description, main  
✅ Edycja package.json  

## 10. NASTĘPNA LEKCJA

**Lekcja 5.2: Instalacja pakietów**
- `npm install <package>`
- Dependencies vs devDependencies
- `npm install` - zainstaluj wszystkie
- `npm update` i `npm outdated`

---

**Godzina**: 35 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4