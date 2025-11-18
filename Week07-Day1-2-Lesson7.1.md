# TYDZIEŃ 7 - DZIEŃ 1-2: Podstawy Express.js

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Instalować i konfigurować Express.js
- Tworzyć prosty serwer HTTP
- Rozumieć metody HTTP: GET, POST, PUT, DELETE
- Definiować route handlers
- Obsługiwać żądania i odpowiedzi

## 2. CZAS POTRZEBNY

**40 minut** (10 min teoria + 30 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Command Prompt/Terminal
- Postman (do testowania API) ✅
- Wiedza z Tygodni 1-6 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Express.js - Web Framework

```javascript
// Express to minimalny framework do tworzenia serwera
const express = require('express');
const app = express();

// app to główny obiekt aplikacji
// Wszystko się przez niego odbywa!
```

**Co robi Express:**
- Obsługuje HTTP requesty (GET, POST, PUT, DELETE)
- Routing - mapowanie URL → handler
- Middleware - przetwarzanie żądań
- Response handling - wysyłanie odpowiedzi
- Error handling - obsługa błędów

### 4.2 HTTP Metody

```
GET    - Pobierz dane
POST   - Stwórz nowe
PUT    - Zaktualizuj istniejące
DELETE - Usuń
PATCH  - Częściowa aktualizacja
```

### 4.3 Route Handler

```javascript
app.get('/path', (req, res) => {
  // req - Request object (dane wejściowe)
  // res - Response object (wysyłasz odpowiedź)
});
```

**req (Request):**
- `req.params` - path parametry
- `req.query` - query string
- `req.body` - body JSON
- `req.headers` - headery HTTP

**res (Response):**
- `res.send()` - wyślij tekst/HTML
- `res.json()` - wyślij JSON
- `res.status()` - status code (200, 404, 500)
- `res.redirect()` - redirect na URL

### 4.4 Status Codes

```
200 ✅ OK - Sukces
201 ✅ Created - Stworzono nowy zasób
400 ❌ Bad Request - Błąd w żądaniu
404 ❌ Not Found - Nie znaleziono
500 ❌ Server Error - Błąd serwera
```

## 5. KROK PO KROKU

### Krok 1: Setup projektu

```bash
# Stwórz folder
mkdir express-app
cd express-app

# Inicjalizuj npm
npm init -y

# Zainstaluj express
npm install express

# Zainstaluj nodemon (auto-restart)
npm install -D nodemon

# Otwórz w VSCode
code .
```

### Krok 2: Konfiguruj package.json

**Plik: `package.json` - zmień scripts**

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

### Krok 3: Stwórz prosty serwer

**Plik: `app.js`**

```javascript
const express = require('express');

// Utwórz aplikację Express
const app = express();

// Definiuj port
const PORT = 3000;

// GET - Pobierz dane
app.get('/', (req, res) => {
  res.send('👋 Witaj w Express!');
});

// Uruchom serwer
app.listen(PORT, () => {
  console.log(`🚀 Serwer słucha na http://localhost:${PORT}`);
});
```

**Uruchom:**

```bash
npm run dev

# Output:
# 🚀 Serwer słucha na http://localhost:3000
```

**Odwiedź:** `http://localhost:3000`

### Krok 4: Różne metody HTTP

**Plik: `app.js`** - Rozszerz kod:

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

// Middleware do parsowania JSON
app.use(express.json());

// In-memory database
let todos = [
  { id: 1, title: 'Nauczyć się Express', completed: false }
];

// ========================================
// GET - Pobierz wszystkie
// ========================================
app.get('/todos', (req, res) => {
  console.log('📥 GET /todos');
  res.json({
    status: 'success',
    data: todos
  });
});

// ========================================
// GET - Pobierz jeden (z parametrem)
// ========================================
app.get('/todos/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const todo = todos.find(t => t.id === id);

  if (!todo) {
    return res.status(404).json({
      status: 'error',
      message: 'Todo nie znaleziono'
    });
  }

  res.json({
    status: 'success',
    data: todo
  });
});

// ========================================
// POST - Stwórz nowy
// ========================================
app.post('/todos', (req, res) => {
  const { title } = req.body;

  if (!title) {
    return res.status(400).json({
      status: 'error',
      message: 'Title jest wymagany'
    });
  }

  const newTodo = {
    id: todos.length + 1,
    title,
    completed: false
  };

  todos.push(newTodo);

  res.status(201).json({
    status: 'success',
    data: newTodo
  });
});

// ========================================
// PUT - Zaktualizuj
// ========================================
app.put('/todos/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const todo = todos.find(t => t.id === id);

  if (!todo) {
    return res.status(404).json({
      status: 'error',
      message: 'Todo nie znaleziono'
    });
  }

  // Aktualizuj pola które są w request body
  if (req.body.title) {
    todo.title = req.body.title;
  }

  if (typeof req.body.completed === 'boolean') {
    todo.completed = req.body.completed;
  }

  res.json({
    status: 'success',
    data: todo
  });
});

// ========================================
// DELETE - Usuń
// ========================================
app.delete('/todos/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const index = todos.findIndex(t => t.id === id);

  if (index === -1) {
    return res.status(404).json({
      status: 'error',
      message: 'Todo nie znaleziono'
    });
  }

  const deleted = todos.splice(index, 1)[0];

  res.json({
    status: 'success',
    message: 'Todo usunięte',
    data: deleted
  });
});

// ========================================
// 404 Handler - Ostatni!
// ========================================
app.use((req, res) => {
  res.status(404).json({
    status: 'error',
    message: 'Ruta nie znaleziona'
  });
});

// Uruchom serwer
app.listen(PORT, () => {
  console.log(`🚀 Serwer słucha na http://localhost:${PORT}`);
  console.log(`
Dostępne endpointy:
  GET    /todos        - Pobierz wszystkie
  GET    /todos/:id    - Pobierz jeden
  POST   /todos        - Stwórz nowy
  PUT    /todos/:id    - Zaktualizuj
  DELETE /todos/:id    - Usuń
  `);
});
```

### Krok 5: Testowanie w Postmanie

**GET /todos**
```
GET http://localhost:3000/todos
```

**POST /todos**
```
POST http://localhost:3000/todos
Body (JSON):
{
  "title": "Nauczyć się middleware"
}
```

**PUT /todos/1**
```
PUT http://localhost:3000/todos/1
Body (JSON):
{
  "completed": true,
  "title": "Nauczyć się Express ✅"
}
```

**DELETE /todos/1**
```
DELETE http://localhost:3000/todos/1
```

### Krok 6: Query Parametry

**Plik: `app.js`** - Dodaj nowy endpoint:

```javascript
// GET z query parametrami
app.get('/search', (req, res) => {
  // http://localhost:3000/search?q=express&limit=5
  const query = req.query.q;
  const limit = req.query.limit || 10;

  res.json({
    status: 'success',
    query: query,
    limit: limit,
    message: `Szukasz: ${query} (limit: ${limit})`
  });
});
```

**Test:**
```
GET http://localhost:3000/search?q=express&limit=5
```

### Krok 7: Różne response typy

**Plik: `app.js`** - Dodaj nowe endpointy:

```javascript
// HTML response
app.get('/html', (req, res) => {
  res.send(`
    <!DOCTYPE html>
    <html>
      <body>
        <h1>Witaj w Express!</h1>
        <p>Możesz zwracać HTML 📄</p>
      </body>
    </html>
  `);
});

// JSON response
app.get('/json', (req, res) => {
  res.json({
    message: 'JSON response 🎯',
    status: 'ok'
  });
});

// Redirect
app.get('/redirect-me', (req, res) => {
  res.redirect('/');
});

// Download file
app.get('/download', (req, res) => {
  res.download('./package.json');
});

// Custom headers i status
app.get('/custom', (req, res) => {
  res
    .status(418)  // I'm a teapot
    .set('X-Custom-Header', 'Hello!')
    .send('Custom response 🚀');
});
```

### Krok 8: Error handling

**Plik: `app.js`** - Dodaj error endpoint:

```javascript
// Endpoint do testowania błędów
app.get('/error', (req, res) => {
  throw new Error('💥 Przykładowy błąd!');
});

// Error handling middleware (na końcu!)
app.use((err, req, res, next) => {
  console.error('❌ Błąd:', err.message);
  res.status(500).json({
    status: 'error',
    message: err.message
  });
});
```

## 6. KOD DO SKOPIOWANIA

### Pełny Express serwer - Template

```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes
app.get('/', (req, res) => {
  res.json({ message: 'Welcome to Express!' });
});

// Error handling
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({
    status: 'error',
    message: err.message
  });
});

// 404
app.use((req, res) => {
  res.status(404).json({ message: 'Not found' });
});

// Start server
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: CRUD API

Stwórz CRUD API dla zasobu (np. books, users, posts):
- GET /books - wszystkie
- GET /books/:id - jeden
- POST /books - stwórz
- PUT /books/:id - zaktualizuj
- DELETE /books/:id - usuń

### Ćwiczenie 2: Query + Path Parametry

Dodaj endpoint z obu typami parametrów:
```
GET /items/:id?sort=asc&limit=10
```

### Ćwiczenie 3: Status Codes

Zwróć odpowiednie status codes:
- 201 dla POST
- 404 gdy nie znaleziono
- 400 dla błędnych danych

## 8. CZĘSTE BŁĘDY

### Błąd 1: Middleware musi być przed routes

```javascript
// ❌ BŁĄD
app.get('/test', (req, res) => {});
app.use(express.json());  // Za late!

// ✅ DOBRZE
app.use(express.json());  // Najpierw middleware
app.get('/test', (req, res) => {});
```

### Błąd 2: Brakuje res.send() lub res.json()

```javascript
// ❌ BŁĄD
app.get('/test', (req, res) => {
  const data = { message: 'test' };
  // Nic nie zwrócił!
});

// ✅ DOBRZE
app.get('/test', (req, res) => {
  res.json({ message: 'test' });
});
```

### Błąd 3: 404 handler na początku

```javascript
// ❌ BŁĄD
app.use((req, res) => {
  res.status(404).send('Not found');
});

app.get('/test', (req, res) => {  // Nigdy nie zadziała!
  res.send('test');
});

// ✅ DOBRZE - 404 NA KOŃCU
app.get('/test', (req, res) => {
  res.send('test');
});

app.use((req, res) => {
  res.status(404).send('Not found');
});
```

### Błąd 4: JSON body bez middleware

```javascript
// ❌ BŁĄD
app.post('/data', (req, res) => {
  console.log(req.body);  // undefined!
});

// ✅ DOBRZE
app.use(express.json());
app.post('/data', (req, res) => {
  console.log(req.body);  // { ... }
});
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Instalacja Express  
✅ Tworzenie serwera HTTP  
✅ Metody HTTP: GET, POST, PUT, DELETE  
✅ Route handlers - (req, res)  
✅ Status codes - 200, 201, 400, 404, 500  
✅ Query i path parametry  
✅ Różne typy response  
✅ Error handling  

## 10. NASTĘPNA LEKCJA

**Lekcja 7.2: Routing i parametry**
- Definiowanie tras
- Path parametry (/todos/:id)
- Query parametry (?sort=asc)
- Wildcard routes
- Regex routes

---

**Godzina**: 40 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4