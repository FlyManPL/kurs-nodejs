# TYDZIEŃ 2 - DZIEŃ 5-6: Moduł HTTP i Events

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć prostą HTTP serwer
- Obsługiwać żądania i odpowiedzi
- Pracować z EventEmitter
- Tworzyć własne zdarzenia
- Budować interaktywne aplikacje

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Przeglądarka (Chrome, Firefox, Edge)
- Wiedza z lekcji 2.1-2.2 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 HTTP - Protokół Internetu

HTTP = HyperText Transfer Protocol

```
KLIENT (przeglądarka)          SERWER (Node.js)
         │                            │
         │──── REQUEST ──────────────►│
         │                   (GET /api/users)
         │                            │
         │◄──── RESPONSE ─────────────│
         │              (JSON z danymi)
         │                            │
```

**HTTP Status kody:**
- 200 - OK ✅
- 201 - Created ✅
- 400 - Bad Request ❌
- 404 - Not Found ❌
- 500 - Server Error ❌

### 4.2 Request i Response

```javascript
const server = http.createServer((req, res) => {
  // req = żądanie od klienta
  //   - req.url = '/api/users'
  //   - req.method = 'GET', 'POST', 'PUT', 'DELETE'
  //   - req.headers = nagłówki

  // res = odpowiedź do klienta
  //   - res.writeHead(200) = status
  //   - res.write('dane') = treść
  //   - res.end() = zakończ odpowiedź
});
```

### 4.3 EventEmitter - System zdarzeń

EventEmitter pozwala:
1. Emitować zdarzenia (`.emit()`)
2. Słuchać zdarzeń (`.on()`)
3. Wykonywać callback na zdarzenie

```
EMITTER                    LISTENER
   │                           │
   │── emit('login') ────►     │
   │                    ├─► callback()
   │                           │
   │── emit('logout') ────►    │
   │                    ├─► callback()
```

### 4.4 Built-in Events w Node.js

```javascript
const emitter = new EventEmitter();

// Słuchaj
emitter.on('hello', (name) => {
  console.log(`Cześć ${name}!`);
});

// Emituj
emitter.emit('hello', 'Alice');  // Cześć Alice!
```

## 5. KROK PO KROKU

### Część A: HTTP Serwer

#### Krok 1: Najprostszy serwer

**Plik:** `1-simple-server.js`

```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  // Ustaw status i typ odpowiedzi
  res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
  
  // Wyślij odpowiedź
  res.end('Cześć z Node.js!');
});

// Nasłuchuj na porcie 3000
server.listen(3000, () => {
  console.log('✅ Serwer uruchomiony na http://localhost:3000');
});
```

**Uruchomienie:**
```bash
node 1-simple-server.js
```

**Testowanie:**
- Otwórz: http://localhost:3000
- Powinieneś zobaczyć: `Cześć z Node.js!`

#### Krok 2: Routing

**Plik:** `2-routing.js`

```javascript
const http = require('http');
const url = require('url');

const server = http.createServer((req, res) => {
  // Parsuj URL
  const parsedUrl = url.parse(req.url, true);
  const pathname = parsedUrl.pathname;
  
  console.log(`${req.method} ${pathname}`);

  // Routing
  if (pathname === '/' && req.method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
    res.end('<h1>Strona główna</h1>');
  }
  else if (pathname === '/about' && req.method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
    res.end('<h1>O nas</h1>');
  }
  else if (pathname === '/api/users' && req.method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify([
      { id: 1, name: 'Alice' },
      { id: 2, name: 'Bob' }
    ]));
  }
  else {
    res.writeHead(404, { 'Content-Type': 'text/plain; charset=utf-8' });
    res.end('404 - Strona nie znaleziona');
  }
});

server.listen(3000, () => {
  console.log('✅ Serwer na http://localhost:3000');
  console.log('\nTestuj:\n- http://localhost:3000\n- http://localhost:3000/about\n- http://localhost:3000/api/users');
});
```

**Testowanie:**
```
http://localhost:3000         → Strona główna
http://localhost:3000/about   → O nas
http://localhost:3000/api/users → JSON
```

#### Krok 3: Query parametry

**Plik:** `3-query-params.js`

```javascript
const http = require('http');
const url = require('url');

const server = http.createServer((req, res) => {
  const parsedUrl = url.parse(req.url, true);
  const query = parsedUrl.query;

  res.writeHead(200, { 'Content-Type': 'application/json' });

  if (parsedUrl.pathname === '/search') {
    const searchTerm = query.q || 'brak';
    const page = query.page || 1;

    res.end(JSON.stringify({
      search: searchTerm,
      page: page,
      results: ['Wynik 1', 'Wynik 2', 'Wynik 3']
    }));
  } else {
    res.end(JSON.stringify({ message: 'OK' }));
  }
});

server.listen(3000);
console.log('Testuj: http://localhost:3000/search?q=Node.js&page=2');
```

### Część B: EventEmitter

#### Krok 4: Custom Events

**Plik:** `4-event-emitter.js`

```javascript
const EventEmitter = require('events');

// Utwórz klasa z EventEmitter
class UserManager extends EventEmitter {
  login(username) {
    console.log(`${username} zalogowany`);
    this.emit('login', { user: username, time: new Date() });
  }

  logout(username) {
    console.log(`${username} wylogowany`);
    this.emit('logout', { user: username });
  }

  error(message) {
    this.emit('error', { message });
  }
}

// Użyj
const manager = new UserManager();

// Słuchaj zdarzeń
manager.on('login', (data) => {
  console.log(`✅ Login event: ${data.user}`);
});

manager.on('logout', (data) => {
  console.log(`✅ Logout event: ${data.user}`);
});

manager.on('error', (data) => {
  console.error(`❌ Error: ${data.message}`);
});

// Testuj
console.log('=== Event Emitter Demo ===\n');
manager.login('Alice');
manager.login('Bob');
manager.logout('Alice');
manager.error('Connection lost');
```

**Uruchomienie:**
```bash
node 4-event-emitter.js
```

#### Krok 5: Serwer z EventEmitter

**Plik:** `5-server-with-events.js`

```javascript
const http = require('http');
const EventEmitter = require('events');

class RequestTracker extends EventEmitter {
  trackRequest(method, path) {
    this.emit('request', { method, path, time: new Date() });
  }
}

const tracker = new RequestTracker();

// Monitoruj żądania
tracker.on('request', (data) => {
  console.log(`📊 [${data.method}] ${data.path}`);
});

const server = http.createServer((req, res) => {
  tracker.trackRequest(req.method, req.url);

  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('OK');
});

server.listen(3000);
console.log('✅ Serwer uruchomiony. Odwiedź http://localhost:3000');
```

### Część C: Pełny projekt

#### Krok 6: TODO Serwer

**Plik:** `app.js` (główny)

```javascript
const http = require('http');
const url = require('url');
const fs = require('fs');
const path = require('path');
const EventEmitter = require('events');

// Database symulowana
let todos = [];
let nextId = 1;

// Event tracking
class EventTracker extends EventEmitter {}
const tracker = new EventTracker();

tracker.on('todos-updated', () => {
  console.log(`📝 Todos updated at ${new Date().toLocaleTimeString('pl-PL')}`);
});

const server = http.createServer((req, res) => {
  const parsedUrl = url.parse(req.url, true);
  const pathname = parsedUrl.pathname;
  const method = req.method;

  console.log(`${method} ${pathname}`);

  // ROUTING
  if (pathname === '/' && method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
    res.end(renderHTML());
  }
  else if (pathname === '/api/todos' && method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify(todos));
  }
  else if (pathname === '/api/todos' && method === 'POST') {
    let body = '';
    req.on('data', chunk => body += chunk);
    req.on('end', () => {
      const todo = JSON.parse(body);
      const newTodo = {
        id: nextId++,
        title: todo.title,
        completed: false
      };
      todos.push(newTodo);
      tracker.emit('todos-updated');

      res.writeHead(201, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify(newTodo));
    });
  }
  else if (pathname.startsWith('/api/todos/') && method === 'PUT') {
    const id = parseInt(pathname.split('/')[3]);
    let body = '';
    req.on('data', chunk => body += chunk);
    req.on('end', () => {
      const todo = todos.find(t => t.id === id);
      if (todo) {
        todo.completed = !todo.completed;
        tracker.emit('todos-updated');
        res.writeHead(200, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify(todo));
      } else {
        res.writeHead(404);
        res.end('Not found');
      }
    });
  }
  else {
    res.writeHead(404);
    res.end('Not found');
  }
});

function renderHTML() {
  return `
    <!DOCTYPE html>
    <html>
    <head>
      <meta charset="utf-8">
      <title>TODO App</title>
      <style>
        body { font-family: Arial; max-width: 600px; margin: 50px auto; }
        input { padding: 10px; width: 70%; }
        button { padding: 10px 20px; cursor: pointer; }
        .todo { padding: 10px; margin: 10px 0; background: #f0f0f0; }
        .done { text-decoration: line-through; color: gray; }
      </style>
    </head>
    <body>
      <h1>📝 TODO App</h1>
      <input id="input" type="text" placeholder="Nowe zadanie">
      <button onclick="addTodo()">Dodaj</button>
      <div id="list"></div>

      <script>
        async function loadTodos() {
          const res = await fetch('/api/todos');
          const todos = await res.json();
          const list = document.getElementById('list');
          list.innerHTML = todos.map(t => `
            <div class="todo ${t.completed ? 'done' : ''}">
              <input type="checkbox" ${t.completed ? 'checked' : ''} 
                onclick="toggleTodo(${t.id})">
              ${t.title}
            </div>
          `).join('');
        }

        async function addTodo() {
          const input = document.getElementById('input');
          const res = await fetch('/api/todos', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ title: input.value })
          });
          input.value = '';
          loadTodos();
        }

        async function toggleTodo(id) {
          await fetch('/api/todos/' + id, { method: 'PUT' });
          loadTodos();
        }

        loadTodos();
      </script>
    </body>
    </html>
  `;
}

server.listen(3000, () => {
  console.log('✅ Serwer TODO na http://localhost:3000');
});
```

## 6. KOD DO SKOPIOWANIA

Wszystkie pliki znajdują się wyżej (kroki 1-6).

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: JSON API

Stwórz serwer zwracający JSON z listą produktów:

```
GET /api/products      → wszystkie
GET /api/products/1    → jeden
POST /api/products     → dodaj
```

### Ćwiczenie 2: Custom Events

Stwórz aplikację ze zdarzeniami:
- 'start' - serwer start
- 'request' - nowe żądanie
- 'shutdown' - zamknięcie

### Ćwiczenie 3: Logger serwera

Stwórz EventEmitter, który loguje wszystkie żądania do pliku.

## 8. CZĘSTE BŁĘDY

### Błąd 1: "Port already in use"

```javascript
// ❌ Port zajęty
server.listen(3000);

// ✅ Użyj inny
server.listen(3001);
```

### Błąd 2: "Nagłówki już wysłane"

```javascript
// ❌ BŁĄD
res.writeHead(200);
res.writeHead(404);  // Za późno!

// ✅ DOBRZE
res.writeHead(200);
res.end();
```

### Błąd 3: Zapomnienie res.end()

```javascript
// ❌ BŁĄD
res.write('dane');
// Klient czeka!

// ✅ DOBRZE
res.write('dane');
res.end();  // Wyślij!
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Tworzenie HTTP serwera  
✅ Routing żądań  
✅ Query parametry  
✅ EventEmitter  
✅ Custom zdarzenia  
✅ Pełny TODO serwer  

## 10. NASTĘPNA LEKCJA

**Lekcja 2.4: Sesja praktyczna - Projekt**
- Integracja FS, Path, HTTP
- Pełna aplikacja

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Jutro (finał Tygodnia 2)