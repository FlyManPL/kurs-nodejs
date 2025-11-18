# TYDZIEŃ 5 - DZIEŃ 7: Sesja praktyczna - NPM project setup

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć nowy projekt z npm init
- Instalować popularne pakiety
- Konfigurować npm scripts
- Pracować z zainstalowanymi pakietami
- Zarządzać zależnościami projektu

## 2. CZAS POTRZEBNY

**50 minut** (45 min kodowanie + 5 min testowanie)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Command Prompt/Terminal
- Wiedza z lekcji 5.1-5.3 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Pełny workflow npm

```
1. npm init -y              → Stwórz package.json
2. npm install <package>    → Zainstaluj pakiety
3. Edytuj package.json      → Dodaj scripts
4. npm run <script>         → Uruchom aplikację
5. npm update               → Aktualizuj pakiety
```

### 4.2 Popularne pakiety do projektu

```json
{
  "dependencies": {
    "express": "Web framework",
    "axios": "HTTP client",
    "lodash": "Utility functions",
    "moment": "Date/time",
    "dotenv": "Environment variables"
  },
  "devDependencies": {
    "nodemon": "Auto-restart",
    "mocha": "Testing",
    "jest": "Testing"
  }
}
```

## 5. KROK PO KROKU

### Projekt: Full Stack Todo App

**Cel:** Aplikacja Todo z Express, Lodash, Moment, Axios

### Krok 1: Setup projektu

```bash
# Stwórz folder projektu
mkdir todo-app
cd todo-app

# Inicjalizuj npm
npm init -y

# Otwórz w VSCode
code .
```

### Krok 2: Zainstaluj production dependencies

```bash
# Web framework
npm install express

# HTTP client (do pobierania danych)
npm install axios

# Utility functions
npm install lodash

# Date/time library
npm install moment

# Environment variables
npm install dotenv
```

**Po instalacji sprawdź package.json:**

```json
{
  "dependencies": {
    "axios": "^1.6.0",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "lodash": "^4.17.21",
    "moment": "^2.29.4"
  }
}
```

### Krok 3: Zainstaluj dev dependencies

```bash
# Auto-restart
npm install -D nodemon

# Testing
npm install -D mocha
```

### Krok 4: Konfiguruj npm scripts

**Edytuj package.json - sekcja scripts:**

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "mocha test/**/*.js",
    "info": "echo Running Todo App v1.0.0"
  }
}
```

### Krok 5: Stwórz główny plik - app.js

**Plik: `app.js`**

```javascript
// app.js - Main application file
require('dotenv').config();

const express = require('express');
const axios = require('axios');
const _ = require('lodash');
const moment = require('moment');

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(express.json());

// In-memory database
let todos = [
  { id: 1, title: 'Learn Node.js', completed: false, createdAt: moment().format() },
  { id: 2, title: 'Learn Express', completed: false, createdAt: moment().format() },
  { id: 3, title: 'Build API', completed: false, createdAt: moment().format() }
];

// ============================================================================
// ROUTES
// ============================================================================

// GET all todos
app.get('/todos', (req, res) => {
  const sorted = _.sortBy(todos, 'createdAt').reverse();
  res.json({
    total: sorted.length,
    todos: sorted
  });
});

// GET single todo
app.get('/todos/:id', (req, res) => {
  const todo = _.find(todos, { id: parseInt(req.params.id) });
  if (!todo) {
    return res.status(404).json({ error: 'Todo not found' });
  }
  res.json(todo);
});

// POST create todo
app.post('/todos', (req, res) => {
  const { title } = req.body;
  
  if (!title || title.trim() === '') {
    return res.status(400).json({ error: 'Title is required' });
  }

  const newTodo = {
    id: _.max(_.map(todos, 'id')) + 1,
    title: title.trim(),
    completed: false,
    createdAt: moment().format()
  };

  todos.push(newTodo);
  res.status(201).json(newTodo);
});

// PUT update todo
app.put('/todos/:id', (req, res) => {
  const todo = _.find(todos, { id: parseInt(req.params.id) });
  
  if (!todo) {
    return res.status(404).json({ error: 'Todo not found' });
  }

  const { title, completed } = req.body;
  
  if (title) todo.title = title;
  if (typeof completed === 'boolean') todo.completed = completed;
  
  res.json(todo);
});

// DELETE todo
app.delete('/todos/:id', (req, res) => {
  const index = _.findIndex(todos, { id: parseInt(req.params.id) });
  
  if (index === -1) {
    return res.status(404).json({ error: 'Todo not found' });
  }

  const deleted = todos.splice(index, 1)[0];
  res.json({ deleted });
});

// Stats endpoint
app.get('/stats', (req, res) => {
  const completed = _.filter(todos, { completed: true }).length;
  const pending = todos.length - completed;
  
  res.json({
    total: todos.length,
    completed,
    pending,
    completionRate: `${Math.round((completed / todos.length) * 100)}%`
  });
});

// ============================================================================
// SERVER START
// ============================================================================

app.listen(PORT, () => {
  console.log(`
🚀 Todo App Server
📡 Running on http://localhost:${PORT}
🕐 Started at ${moment().format('YYYY-MM-DD HH:mm:ss')}

Available endpoints:
  GET    /todos           - Get all todos
  GET    /todos/:id       - Get single todo
  POST   /todos           - Create todo
  PUT    /todos/:id       - Update todo
  DELETE /todos/:id       - Delete todo
  GET    /stats           - Get statistics
  `);
});

module.exports = app;
```

### Krok 6: Stwórz .env file

**Plik: `.env`**

```
PORT=3000
NODE_ENV=development
APP_NAME=Todo App
```

### Krok 7: Stwórz .gitignore

**Plik: `.gitignore`**

```
node_modules/
.env
.DS_Store
*.log
```

### Krok 8: Uruchom aplikację

```bash
# Development mode (z auto-restartem)
npm run dev

# Output:
# 🚀 Todo App Server
# 📡 Running on http://localhost:3000
# 🕐 Started at 2025-11-17 22:15:00
```

### Krok 9: Testowanie API w PowerShell/Bash

```powershell
# GET all todos
Invoke-WebRequest -Uri http://localhost:3000/todos

# POST new todo
$body = @{ title = "Learn MongoDB" } | ConvertTo-Json
Invoke-WebRequest -Uri http://localhost:3000/todos `
  -Method Post `
  -Body $body `
  -ContentType "application/json"

# GET stats
Invoke-WebRequest -Uri http://localhost:3000/stats

# PUT update todo
$body = @{ completed = $true } | ConvertTo-Json
Invoke-WebRequest -Uri http://localhost:3000/todos/1 `
  -Method Put `
  -Body $body `
  -ContentType "application/json"

# DELETE todo
Invoke-WebRequest -Uri http://localhost:3000/todos/1 -Method Delete
```

### Krok 10: Stwórz test file (opcjonalnie)

**Plik: `test/app.test.js`**

```javascript
const assert = require('assert');
const app = require('../app');

describe('Todo App', () => {
  it('should start without errors', () => {
    assert.ok(app);
  });
});
```

**Uruchom testy:**

```bash
npm test
```

## 6. KOD DO SKOPIOWANIA

### package.json - Complete

```json
{
  "name": "todo-app",
  "version": "1.0.0",
  "description": "Todo application with Express, Lodash, Moment",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "mocha test/**/*.js",
    "info": "node -e \"console.log(require('./package.json').description)\""
  },
  "keywords": ["todo", "express", "lodash", "moment"],
  "author": "Your Name",
  "license": "MIT",
  "dependencies": {
    "axios": "^1.6.0",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "lodash": "^4.17.21",
    "moment": "^2.29.4"
  },
  "devDependencies": {
    "mocha": "^10.2.0",
    "nodemon": "^3.0.1"
  }
}
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Dodaj nowy pakiet

```bash
# Zainstaluj uuid
npm install uuid

# Użyj w app.js zamiast incrementu ID
const { v4: uuidv4 } = require('uuid');
id: uuidv4()
```

### Ćwiczenie 2: Zmień port

Zmień `.env`:
```
PORT=5000
```

Uruchom `npm run dev` - powinien słuchać na porcie 5000.

### Ćwiczenie 3: Dodaj nowy endpoint

Dodaj endpoint `/health` który zwraca:
```json
{
  "status": "OK",
  "timestamp": "2025-11-17T22:15:00Z"
}
```

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie zainstalowania pakietu

```javascript
// ❌ BŁĄD
const express = require('express');
// Error: Cannot find module 'express'

// ✅ DOBRZE
// npm install express
const express = require('express');
```

### Błąd 2: .env nie załadowany

```javascript
// ❌ BŁĄD
const PORT = process.env.PORT;  // undefined

// ✅ DOBRZE
require('dotenv').config();
const PORT = process.env.PORT || 3000;
```

### Błąd 3: node_modules w Git

```bash
# ❌ NIGDY
git add node_modules/

# ✅ DOBRZE
echo "node_modules/" >> .gitignore
git add .gitignore package.json package-lock.json
```

## 9. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 5:

**Lekcja 5.1:**
✅ npm init i npm init -y
✅ Struktura package.json
✅ Semantyczne wersjonowanie

**Lekcja 5.2:**
✅ npm install - instalacja pakietów
✅ Dependencies vs devDependencies
✅ npm update i npm outdated

**Lekcja 5.3:**
✅ npm scripts
✅ npm run <script>
✅ Pre/Post hooks

**Lekcja 5.4 (dzisiaj):**
✅ Pełny workflow npm
✅ Todo App z Express, Lodash, Moment
✅ REST API
✅ Testowanie API

## 10. NASTĘPNA LEKCJA

**TYDZIEŃ 6: Zaawansowana zarządzanie pakietami**

Lekcja 6.1: Wersjonowanie i lock files
- `package-lock.json`
- `npm-shrinkwrap.json`
- `npm ci` vs `npm install`

---

**Godzina**: 50 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 5 - NPM OPANOWANY!

---

## 📊 POSTĘP NAUKI

```
Tydzień 1: Fundamenty ✅
Tydzień 2: Moduły ✅
Tydzień 3: Promises ✅
Tydzień 4: Async/Await ✅
Tydzień 5: NPM ✅
    ↓
Tydzień 6: Zaawansowane NPM ← NASTĘPNIE
Tygodnie 7-8: Express.js
Tygodnie 9-10: MongoDB
```

---

**Gratulacje! Opanowałeś NPM!** 🎉