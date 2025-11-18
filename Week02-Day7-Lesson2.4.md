# TYDZIEŃ 2 - DZIEŃ 7: Sesja Praktyczna - Projekt

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Integrować FS, Path, HTTP, Events w jeden projekt
- Budować pełną aplikację ze zmieniającymi się danymi
- Obsługiwać request/response z plikami JSON
- Tworzyć i testować API

## 2. CZAS POTRZEBNY

**60 minut** (10 min teoria + 50 min kodowanie i testowanie)

## 3. WYMAGANE NARZĘDZIA

- Node.js ✅
- VSCode ✅
- Command Prompt ✅
- Przeglądarka ✅
- Wiedza z lekcji 2.1-2.3 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Architektura projektu

```
blog-api/
├── data/
│   ├── posts.json
│   └── comments.json
├── modules/
│   ├── database.js
│   ├── logger.js
│   └── api.js
├── app.js
└── README.md
```

### 4.2 MVC-like pattern

```
REQUEST
  │
  ├─► API Route (app.js)
  │     │
  │     ├─► Database Module (modules/database.js)
  │     │     └─► FS (read/write JSON)
  │     │
  │     └─► Logger Module (modules/logger.js)
  │           └─► Events (track operations)
  │
  └─► RESPONSE
```

## 5. KROK PO KROKU

### Projekt: Blog API

**Cel:** Prosty blog API - CRUD operacje na postach i komentarzach

### Krok 1: Struktura

```bash
mkdir blog-api
cd blog-api
mkdir data modules
```

### Krok 2: Dane startowe

**Plik:** `data/posts.json`

```json
[
  {
    "id": 1,
    "title": "Nauka Node.js",
    "content": "Node.js to runtime JavaScript...",
    "author": "Alice",
    "createdAt": "2024-01-15T10:00:00Z"
  },
  {
    "id": 2,
    "title": "Bazy danych",
    "content": "MongoDB to NoSQL baza danych...",
    "author": "Bob",
    "createdAt": "2024-01-16T10:00:00Z"
  }
]
```

**Plik:** `data/comments.json`

```json
[
  {
    "id": 1,
    "postId": 1,
    "author": "Charlie",
    "content": "Super artykuł!",
    "createdAt": "2024-01-15T11:00:00Z"
  }
]
```

### Krok 3: Logger moduł

**Plik:** `modules/logger.js`

```javascript
const fs = require('fs');
const path = require('path');
const EventEmitter = require('events');

class Logger extends EventEmitter {
  constructor(logDir = 'logs') {
    super();
    this.logDir = logDir;
    this.ensureLogDir();
  }

  ensureLogDir() {
    if (!fs.existsSync(this.logDir)) {
      fs.mkdirSync(this.logDir, { recursive: true });
    }
  }

  log(level, message, data = {}) {
    const timestamp = new Date().toISOString();
    const logEntry = {
      timestamp,
      level,
      message,
      data
    };

    // Wyświetl w konsoli
    const color = this.getColor(level);
    console.log(`${color}[${level}]${this.reset} ${message}`);

    // Zapisz do pliku
    const logFile = path.join(this.logDir, `${level.toLowerCase()}.log`);
    fs.appendFileSync(logFile, JSON.stringify(logEntry) + '\n');

    // Emituj event
    this.emit(level.toLowerCase(), logEntry);
  }

  info(message, data) {
    this.log('INFO', message, data);
  }

  error(message, data) {
    this.log('ERROR', message, data);
  }

  success(message, data) {
    this.log('SUCCESS', message, data);
  }

  getColor(level) {
    const colors = {
      'INFO': '\x1b[36m',
      'ERROR': '\x1b[31m',
      'SUCCESS': '\x1b[32m'
    };
    return colors[level] || '';
  }

  get reset() {
    return '\x1b[0m';
  }
}

module.exports = Logger;
```

### Krok 4: Database moduł

**Plik:** `modules/database.js`

```javascript
const fs = require('fs');
const path = require('path');

class Database {
  constructor(dataDir = 'data') {
    this.dataDir = dataDir;
    this.postsFile = path.join(dataDir, 'posts.json');
    this.commentsFile = path.join(dataDir, 'comments.json');
  }

  // === POSTS ===

  getPosts() {
    try {
      const data = fs.readFileSync(this.postsFile, 'utf8');
      return JSON.parse(data);
    } catch (err) {
      return [];
    }
  }

  getPostById(id) {
    const posts = this.getPosts();
    return posts.find(p => p.id === parseInt(id));
  }

  createPost(title, content, author) {
    const posts = this.getPosts();
    const newPost = {
      id: posts.length > 0 ? Math.max(...posts.map(p => p.id)) + 1 : 1,
      title,
      content,
      author,
      createdAt: new Date().toISOString()
    };
    posts.push(newPost);
    this.savePosts(posts);
    return newPost;
  }

  updatePost(id, updates) {
    const posts = this.getPosts();
    const post = posts.find(p => p.id === parseInt(id));
    if (post) {
      Object.assign(post, updates, { updatedAt: new Date().toISOString() });
      this.savePosts(posts);
    }
    return post;
  }

  deletePost(id) {
    let posts = this.getPosts();
    const initialLength = posts.length;
    posts = posts.filter(p => p.id !== parseInt(id));
    if (posts.length < initialLength) {
      this.savePosts(posts);
      return true;
    }
    return false;
  }

  savePosts(posts) {
    fs.writeFileSync(this.postsFile, JSON.stringify(posts, null, 2));
  }

  // === COMMENTS ===

  getComments(postId = null) {
    try {
      const data = fs.readFileSync(this.commentsFile, 'utf8');
      let comments = JSON.parse(data);
      if (postId) {
        comments = comments.filter(c => c.postId === parseInt(postId));
      }
      return comments;
    } catch (err) {
      return [];
    }
  }

  createComment(postId, author, content) {
    const comments = this.getComments();
    const newComment = {
      id: comments.length > 0 ? Math.max(...comments.map(c => c.id)) + 1 : 1,
      postId: parseInt(postId),
      author,
      content,
      createdAt: new Date().toISOString()
    };
    comments.push(newComment);
    this.saveComments(comments);
    return newComment;
  }

  deleteComment(id) {
    let comments = this.getComments();
    const initialLength = comments.length;
    comments = comments.filter(c => c.id !== parseInt(id));
    if (comments.length < initialLength) {
      this.saveComments(comments);
      return true;
    }
    return false;
  }

  saveComments(comments) {
    fs.writeFileSync(this.commentsFile, JSON.stringify(comments, null, 2));
  }
}

module.exports = Database;
```

### Krok 5: API moduł

**Plik:** `modules/api.js`

```javascript
const http = require('http');
const url = require('url');

class API {
  constructor(db, logger) {
    this.db = db;
    this.logger = logger;
  }

  createServer() {
    return http.createServer((req, res) => {
      const parsedUrl = url.parse(req.url, true);
      const pathname = parsedUrl.pathname;
      const method = req.method;

      this.logger.info(`${method} ${pathname}`);

      // CORS Headers
      res.setHeader('Access-Control-Allow-Origin', '*');
      res.setHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
      res.setHeader('Content-Type', 'application/json; charset=utf-8');

      try {
        // === POSTS ===
        if (pathname === '/api/posts' && method === 'GET') {
          const posts = this.db.getPosts();
          this.sendJSON(res, 200, posts);
        }
        else if (pathname.match(/^\/api\/posts\/\d+$/) && method === 'GET') {
          const id = pathname.split('/')[3];
          const post = this.db.getPostById(id);
          if (post) {
            this.sendJSON(res, 200, post);
          } else {
            this.sendJSON(res, 404, { error: 'Post not found' });
          }
        }
        else if (pathname === '/api/posts' && method === 'POST') {
          this.handlePostData(req, (body) => {
            const { title, content, author } = JSON.parse(body);
            const post = this.db.createPost(title, content, author);
            this.logger.success('Post created', { id: post.id });
            this.sendJSON(res, 201, post);
          });
        }
        else if (pathname.match(/^\/api\/posts\/\d+$/) && method === 'PUT') {
          const id = pathname.split('/')[3];
          this.handlePostData(req, (body) => {
            const post = this.db.updatePost(id, JSON.parse(body));
            if (post) {
              this.logger.success('Post updated', { id });
              this.sendJSON(res, 200, post);
            } else {
              this.sendJSON(res, 404, { error: 'Post not found' });
            }
          });
        }
        else if (pathname.match(/^\/api\/posts\/\d+$/) && method === 'DELETE') {
          const id = pathname.split('/')[3];
          const deleted = this.db.deletePost(id);
          if (deleted) {
            this.logger.success('Post deleted', { id });
            this.sendJSON(res, 200, { message: 'Post deleted' });
          } else {
            this.sendJSON(res, 404, { error: 'Post not found' });
          }
        }

        // === COMMENTS ===
        else if (pathname === '/api/comments' && method === 'GET') {
          const postId = url.parse(req.url, true).query.postId;
          const comments = this.db.getComments(postId);
          this.sendJSON(res, 200, comments);
        }
        else if (pathname === '/api/comments' && method === 'POST') {
          this.handlePostData(req, (body) => {
            const { postId, author, content } = JSON.parse(body);
            const comment = this.db.createComment(postId, author, content);
            this.logger.success('Comment created', { id: comment.id });
            this.sendJSON(res, 201, comment);
          });
        }

        // === STATUS ===
        else if (pathname === '/api/status' && method === 'GET') {
          const posts = this.db.getPosts().length;
          const comments = this.db.getComments().length;
          this.sendJSON(res, 200, {
            status: 'ok',
            uptime: process.uptime(),
            posts,
            comments
          });
        }

        // === NOT FOUND ===
        else {
          this.sendJSON(res, 404, { error: 'Endpoint not found' });
        }
      } catch (err) {
        this.logger.error('Server error', { error: err.message });
        this.sendJSON(res, 500, { error: 'Internal server error' });
      }
    });
  }

  handlePostData(req, callback) {
    let body = '';
    req.on('data', chunk => {
      body += chunk.toString();
    });
    req.on('end', () => {
      callback(body);
    });
  }

  sendJSON(res, statusCode, data) {
    res.writeHead(statusCode);
    res.end(JSON.stringify(data, null, 2));
  }
}

module.exports = API;
```

### Krok 6: Główna aplikacja

**Plik:** `app.js`

```javascript
const API = require('./modules/api');
const Database = require('./modules/database');
const Logger = require('./modules/logger');

// Inicjalizuj moduły
const logger = new Logger('logs');
const db = new Database('data');
const api = new API(db, logger);

// Uruchom serwer
const server = api.createServer();
const PORT = 3000;

server.listen(PORT, () => {
  console.log('\n╔════════════════════════════════════╗');
  console.log('║       📚 BLOG API SERWER 📚        ║');
  console.log('╚════════════════════════════════════╝\n');
  
  logger.success(`Serwer uruchomiony na http://localhost:${PORT}`);
  
  console.log('\n📚 DOSTĘPNE ENDPOINTS:\n');
  console.log('POSTS:');
  console.log('  GET    /api/posts          - Wszystkie posty');
  console.log('  GET    /api/posts/:id      - Post po ID');
  console.log('  POST   /api/posts          - Utwórz post');
  console.log('  PUT    /api/posts/:id      - Edytuj post');
  console.log('  DELETE /api/posts/:id      - Usuń post');
  
  console.log('\nCOMMENTS:');
  console.log('  GET    /api/comments       - Komentarze');
  console.log('  GET    /api/comments?postId=1 - Komentarze do posta');
  console.log('  POST   /api/comments       - Nowy komentarz');
  
  console.log('\nSTATUS:');
  console.log('  GET    /api/status         - Status serwera');
  console.log('\n');
});
```

### Krok 7: Testowanie

```bash
# Terminal 1 - uruchom serwer
node app.js
```

**Terminal 2 - testuj API:**

```bash
# Pobierz wszystkie posty
curl http://localhost:3000/api/posts

# Pobierz jeden post
curl http://localhost:3000/api/posts/1

# Dodaj nowy post
curl -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Mój post","content":"Treść","author":"Alice"}'

# Edytuj post
curl -X PUT http://localhost:3000/api/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"Zaktualizowany tytuł"}'

# Usuń post
curl -X DELETE http://localhost:3000/api/posts/2

# Pobierz status
curl http://localhost:3000/api/status
```

## 6. KOD DO SKOPIOWANIA

Wszystkie pliki znajdują się wyżej (kroki 1-6).

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Dodaj search

Dodaj endpoint: `GET /api/posts/search?q=Node`

### Ćwiczenie 2: Dodaj sortowanie

Dodaj sortowanie po dacie: `GET /api/posts?sort=newest`

### Ćwiczenie 3: Frontend

Stwórz prosty HTML z formularzem do dodawania postów.

## 8. CZĘSTE BŁĘDY

Patrz lekcje 2.1-2.3 - same moduły

## 9. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 2:

**Lekcja 2.1:**
✅ FS moduł (read/write)

**Lekcja 2.2:**
✅ Path moduł
✅ OS moduł

**Lekcja 2.3:**
✅ HTTP serwer
✅ EventEmitter
✅ Custom zdarzenia

**Lekcja 2.4 (dzisiaj):**
✅ Integracja wszystkich modułów
✅ Pełny CRUD API
✅ Logger z events
✅ Database moduł

## 10. NASTĘPNA LEKCJA

**TYDZIEŃ 3: Asynchroniczność**

Lekcja 3.1: Event Loop
- Makrotasks vs microtasks
- Pętle zdarzeń

---

**Godzina**: 60 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 2 UKOŃCZONY!