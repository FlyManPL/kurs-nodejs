# TYDZIEŃ 5 - DZIEŃ 5-6: Scripts i package.json

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Definiować npm scripts
- Uruchamiać skrypty z `npm run`
- Tworzyć popularne skrypty: start, dev, test, build
- Wykorzystywać parametry w skryptach
- Automatyzować zadania

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Command Prompt/Terminal
- Projekt NPM (z lekcji 5.1-5.2) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 npm scripts - Automatyzacja zadań

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "mocha test/**/*.js",
    "build": "webpack",
    "lint": "eslint .",
    "deploy": "npm run build && npm run test"
  }
}
```

**Typy skryptów:**
- `start` - uruchomienie produkcyjne
- `dev` - uruchomienie developerskie (auto-reload)
- `test` - testy
- `build` - kompilacja/bundling
- `lint` - sprawdzanie kodu
- `deploy` - deployment

### 4.2 Uruchamianie skryptów

```bash
# Specjalne skrypty (bez run):
npm start              # = npm run start
npm test               # = npm run test

# Zwykłe skrypty (z run):
npm run dev            # = nodemon index.js
npm run lint           # = eslint .
npm run deploy         # = npm run build && npm run test
```

### 4.3 Parametry w skryptach

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "PORT=3000 nodemon index.js",
    "build": "webpack --mode production",
    "watch": "nodemon --watch src index.js"
  }
}
```

### 4.4 Łączenie skryptów

```json
{
  "scripts": {
    "build": "webpack",
    "test": "mocha",
    "deploy": "npm run build && npm run test && echo Done!"
  }
}
```

## 5. KROK PO KROKU

### Krok 1: Przygotowanie projektu

```bash
# Stwórz nowy projekt
mkdir npm-scripts
cd npm-scripts
npm init -y

# Zainstaluj nodemon (do dev mode)
npm install -D nodemon

# Otwórz w VSCode
code .
```

### Krok 2: Stwórz główny plik

**Plik: `index.js`**

```javascript
const http = require('http');

const PORT = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
  res.end('🚀 Serwer działa!\n');
});

server.listen(PORT, () => {
  console.log(`📡 Serwer słucha na http://localhost:${PORT}`);
});
```

### Krok 3: Dodaj skrypty do package.json

**Zmień scripts sekcję:**

```json
{
  "name": "npm-scripts",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "dev:port": "PORT=5000 nodemon index.js",
    "test": "echo \"No tests yet\"",
    "info": "echo Running on Node $(node --version)"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### Krok 4: Uruchom skrypty

```bash
# Uruchom start (produkcja)
npm start
# Output: 📡 Serwer słucha na http://localhost:3000

# Uruchom dev (z auto-restartem)
npm run dev
# Output: 📡 Serwer słucha na http://localhost:3000
# [nodemon] restarting when files change...

# Uruchom dev z custom portem
npm run dev:port
# Output: 📡 Serwer słucha na http://localhost:5000

# Uruchom info
npm run info
# Output: Running on Node v18.0.0
```

### Krok 5: Zaawansowane skrypty

**Zaktualizuj package.json:**

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "dev:debug": "node --inspect=0.0.0.0:9229 index.js",
    "serve": "http-server -p 8080",
    "build": "echo 'Building app...' && echo 'Done!'",
    "test": "echo 'Running tests...'",
    "lint": "echo 'Linting code...'",
    "prebuild": "echo 'Preparing build...'",
    "postbuild": "echo 'Build completed!'",
    "all": "npm run build && npm run test && npm run lint"
  }
}
```

### Krok 6: Pre/Post hooks

```bash
# Uruchom build
npm run build

# Output:
# > npm-scripts@1.0.0 prebuild
# > echo 'Preparing build...'
# Preparing build...
#
# > npm-scripts@1.0.0 build
# > echo 'Building app...' && echo 'Done!'
# Building app...
# Done!
#
# > npm-scripts@1.0.0 postbuild
# > echo 'Build completed!'
# Build completed!
```

**Pre/Post hooks automatycznie się uruchamiają!**

### Krok 7: Sekwencyjne i równoległe wykonywanie

**package.json:**

```json
{
  "scripts": {
    "task1": "echo Task 1",
    "task2": "echo Task 2",
    "task3": "echo Task 3",
    "sequence": "npm run task1 && npm run task2 && npm run task3",
    "parallel": "npm run task1 & npm run task2 & npm run task3"
  }
}
```

```bash
# Sekwencyjnie (jedno po drugim)
npm run sequence
# Output:
# Task 1
# Task 2
# Task 3

# Równolegle (wszystkie naraz) - Windows: &, Linux: &
npm run parallel
```

### Krok 8: Skrypt z parametrami

```json
{
  "scripts": {
    "echo": "echo Hello",
    "say": "echo $npm_package_name v$npm_package_version"
  }
}
```

```bash
npm run say
# Output: npm-scripts v1.0.0
```

## 6. KOD DO SKOPIOWANIA

### Kompletny package.json z popularnymi skryptami

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "description": "Moja aplikacja",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "mocha test/**/*.js",
    "build": "webpack --mode production",
    "lint": "eslint src/",
    "format": "prettier --write src/",
    "clean": "rm -rf dist/",
    "all": "npm run lint && npm run build && npm run test"
  },
  "keywords": ["node", "express"],
  "author": "Twoje Imię",
  "license": "MIT",
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1",
    "mocha": "^10.2.0",
    "webpack": "^5.89.0"
  }
}
```

### Serwer HTTP do testowania

```javascript
// server.js
const http = require('http');

const PORT = process.env.PORT || 3000;
const GREETING = process.env.GREETING || 'Hello';

const server = http.createServer((req, res) => {
  const msg = `${GREETING} from port ${PORT}!\n`;
  res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
  res.end(msg);
});

server.listen(PORT, () => {
  console.log(`🚀 Server running on port ${PORT}`);
});
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Stwórz 5 skryptów

Dodaj do package.json:
```json
"scripts": {
  "start": "node index.js",
  "dev": "nodemon index.js",
  "test": "echo Tests running",
  "build": "echo Building...",
  "clean": "echo Cleaning..."
}
```

Uruchom każdy z nich: `npm run <script>`

### Ćwiczenie 2: Pre/Post hooks

Stwórz:
```json
"scripts": {
  "build": "echo Building",
  "prebuild": "echo Before build",
  "postbuild": "echo After build"
}
```

Uruchom `npm run build` i obserwuj Pre/Post.

### Ćwiczenie 3: Sekwencyjne zadania

Stwórz skrypt:
```json
"scripts": {
  "prepare": "npm run clean && npm run lint",
  "clean": "echo Cleaning",
  "lint": "echo Linting"
}
```

Uruchom `npm run prepare`

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie `npm run`

```bash
# ❌ BŁĄD
npm dev              # nie ma `run`

# ✅ DOBRZE
npm run dev          # z `run`

# WYJĄTKI (bez run):
npm start            # start
npm test             # test
```

### Błąd 2: &&  vs ; (Windows vs Linux)

```json
// ❌ BŁĄD na Windows
"scripts": {
  "all": "npm run build; npm run test"
}

// ✅ DOBRZE wszędzie
"scripts": {
  "all": "npm run build && npm run test"
}
```

### Błąd 3: Zmienne środowiskowe

```json
// ❌ BŁĄD - Windows
"dev": "PORT=3000 nodemon index.js"

// ✅ DOBRZE - Windows (use cross-env)
"dev": "cross-env PORT=3000 nodemon index.js"

// ✅ DOBRZE - Linux/Mac
"dev": "PORT=3000 nodemon index.js"
```

### Błąd 4: Brakujący pakiet w devDependencies

```bash
# ❌ BŁĄD
# package.json: "dev": "nodemon index.js"
# Ale nodemon nie zainstalowany!

# ✅ DOBRZE
npm install -D nodemon
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ npm scripts - definiowanie zadań  
✅ npm run - uruchamianie skryptów  
✅ start i test (specjalne, bez run)  
✅ Pre/Post hooks (pre*, post*)  
✅ Sekwencyjne (&&) i równoległy (&) wykonywanie  
✅ Zmienne środowiskowe w skryptach  

## 10. NASTĘPNA LEKCJA

**Lekcja 5.4: Sesja praktyczna**
- Tworzenie nowego projektu z npm init
- Instalacja popularnych pakietów
- Konfiguracja skryptów
- Zainstaluj: lodash, moment, axios

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7