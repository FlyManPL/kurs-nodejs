# TYDZIEŃ 7 - DZIEŃ 5-6: Response handling

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Wysyłać różne typy response
- Ustawiać status codes
- Pracować z headers
- Obsługiwać cookies
- Implementować redirect i download

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Postman do testowania ✅
- Projekt Express ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Response Methods

```javascript
res.send()        // Text/HTML
res.json()        // JSON (najczęściej)
res.sendFile()    // File
res.download()    // Download
res.redirect()    // Redirect 301/302
res.end()         // Zakończ bez danych
```

### 4.2 Status Codes

```
1xx - Informacyjne
2xx - Sukces
  200 OK
  201 Created
  204 No Content
3xx - Redirect
  301 Moved Permanently
  302 Found
  304 Not Modified
4xx - Client Error
  400 Bad Request
  401 Unauthorized
  403 Forbidden
  404 Not Found
5xx - Server Error
  500 Internal Server Error
  503 Service Unavailable
```

### 4.3 Headers

```javascript
res.set('Header-Name', 'value');
res.setHeader('Content-Type', 'application/json');
res.header('X-Custom', 'myvalue');
```

### 4.4 Cookies

```javascript
res.cookie('name', 'value', {
  httpOnly: true,
  secure: true,
  maxAge: 3600000  // 1 hour
});

res.clearCookie('name');
```

## 5. KROK PO KROKU

### Krok 1: Setup

```bash
mkdir express-responses
cd express-responses
npm init -y
npm install express
npm install -D nodemon
code .
```

### Krok 2: package.json

```json
{
  "scripts": {
    "dev": "nodemon app.js"
  }
}
```

### Krok 3: Response Methods

**Plik: `app.js`**

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.use(express.json());

// ========================================
// RES.SEND() - Text/HTML
// ========================================

app.get('/send-text', (req, res) => {
  res.send('Zwracam zwykły tekst 📝');
});

app.get('/send-html', (req, res) => {
  res.send(`
    <!DOCTYPE html>
    <html>
      <body>
        <h1>Witaj!</h1>
        <p>To jest HTML response 🎨</p>
      </body>
    </html>
  `);
});

// ========================================
// RES.JSON() - JSON (najczęściej)
// ========================================

app.get('/json', (req, res) => {
  res.json({
    status: 'success',
    message: 'JSON response 🎯',
    data: {
      id: 1,
      name: 'John',
      email: 'john@example.com'
    }
  });
});

// ========================================
// RES.END() - Bez danych
// ========================================

app.get('/end', (req, res) => {
  res.end();  // Wysyła pusty response
});

app.get('/ping', (req, res) => {
  res.end('pong');
});

// ========================================
// Różne typy
// ========================================

app.get('/array', (req, res) => {
  res.json([1, 2, 3, 4, 5]);
});

app.get('/boolean', (req, res) => {
  res.json(true);  // JSON dla boolean
});

app.get('/null', (req, res) => {
  res.json(null);
});

app.listen(PORT, () => {
  console.log(`🚀 http://localhost:${PORT}`);
});
```

**Test:**
```bash
npm run dev

# W Postmanie:
# GET http://localhost:3000/send-text
# GET http://localhost:3000/json
# GET http://localhost:3000/array
```

### Krok 4: Status Codes

**Plik: `app.js`** - Rozszerz:

```javascript
// ========================================
// STATUS CODES
// ========================================

// 200 OK (default)
app.get('/ok', (req, res) => {
  res.json({ message: '200 OK' });
});

// 201 Created
app.post('/create', (req, res) => {
  res.status(201).json({
    message: 'Zasób stworzony',
    id: 123
  });
});

// 204 No Content
app.delete('/users/1', (req, res) => {
  // Nic nie zwracaj, tylko status
  res.status(204).end();
});

// 400 Bad Request
app.post('/validate', (req, res) => {
  res.status(400).json({
    status: 'error',
    message: 'Niepoprawne dane'
  });
});

// 401 Unauthorized
app.get('/protected', (req, res) => {
  res.status(401).json({
    status: 'error',
    message: 'Musisz się zalogować'
  });
});

// 403 Forbidden
app.get('/admin', (req, res) => {
  res.status(403).json({
    status: 'error',
    message: 'Nie masz dostępu'
  });
});

// 404 Not Found
app.get('/notfound', (req, res) => {
  res.status(404).json({
    status: 'error',
    message: 'Nie znaleziono'
  });
});

// 500 Server Error
app.get('/error', (req, res) => {
  res.status(500).json({
    status: 'error',
    message: 'Wewnętrzny błąd serwera'
  });
});

// Dynamiczny status
app.get('/status/:code', (req, res) => {
  const code = parseInt(req.params.code);
  res.status(code).json({
    statusCode: code,
    message: `Response ze statusem ${code}`
  });
});
```

### Krok 5: Headers

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// HEADERS
// ========================================

// Zmień Content-Type
app.get('/xml', (req, res) => {
  res.set('Content-Type', 'application/xml');
  res.send(`
    <?xml version="1.0"?>
    <root>
      <message>XML response</message>
    </root>
  `);
});

// Custom headers
app.get('/custom-headers', (req, res) => {
  res
    .set('X-Custom-Header', 'MyValue')
    .set('X-Auth-Token', 'token123')
    .set('X-Request-ID', '12345')
    .json({ message: 'Custom headers set' });
});

// Cache headers
app.get('/cacheable', (req, res) => {
  res
    .set('Cache-Control', 'public, max-age=3600')  // 1 hour
    .json({ data: 'This can be cached' });
});

// CORS headers
app.get('/cors', (req, res) => {
  res
    .set('Access-Control-Allow-Origin', '*')
    .set('Access-Control-Allow-Methods', 'GET, POST, PUT')
    .json({ message: 'CORS enabled' });
});

// Security headers
app.get('/secure', (req, res) => {
  res
    .set('X-Content-Type-Options', 'nosniff')
    .set('X-Frame-Options', 'DENY')
    .set('X-XSS-Protection', '1; mode=block')
    .json({ message: 'Security headers set' });
});
```

### Krok 6: Cookies

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// COOKIES
// ========================================

// Ustaw prosty cookie
app.get('/set-cookie', (req, res) => {
  res.cookie('username', 'john');
  res.json({ message: 'Cookie set' });
});

// Ustaw cookie z opcjami
app.get('/set-cookie-secure', (req, res) => {
  res.cookie('sessionId', 'abc123', {
    httpOnly: true,        // Nie dostępny z JS
    secure: true,          // HTTPS only
    maxAge: 3600000,       // 1 hour
    path: '/',
    domain: 'localhost'
  });
  res.json({ message: 'Secure cookie set' });
});

// Wymaż cookie
app.get('/clear-cookie', (req, res) => {
  res.clearCookie('username');
  res.json({ message: 'Cookie cleared' });
});

// Wiele cookies
app.get('/multi-cookie', (req, res) => {
  res.cookie('session', 'xyz789');
  res.cookie('theme', 'dark');
  res.cookie('lang', 'pl');
  res.json({ message: '3 cookies set' });
});
```

### Krok 7: Redirect

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// REDIRECT
// ========================================

// 302 Found (Temporary)
app.get('/old-page', (req, res) => {
  res.redirect('/new-page');
});

app.get('/new-page', (req, res) => {
  res.json({ message: 'Nowa strona' });
});

// 301 Moved Permanently
app.get('/moved', (req, res) => {
  res.redirect(301, '/permanent');
});

app.get('/permanent', (req, res) => {
  res.json({ message: 'Stały adres' });
});

// Redirect na zewnętrzny URL
app.get('/google', (req, res) => {
  res.redirect('https://google.com');
});

// Warunkowy redirect
app.get('/check/:authenticated', (req, res) => {
  if (req.params.authenticated === 'true') {
    res.redirect('/dashboard');
  } else {
    res.redirect('/login');
  }
});

app.get('/dashboard', (req, res) => {
  res.json({ page: 'dashboard' });
});

app.get('/login', (req, res) => {
  res.json({ page: 'login' });
});
```

### Krok 8: Łańcuchowanie Methods

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// ŁAŃCUCHOWANIE METHODS
// ========================================

app.get('/chain', (req, res) => {
  res
    .status(200)
    .set('X-Custom', 'value')
    .cookie('token', 'abc123')
    .json({
      status: 'success',
      message: 'Łańcuchowanie methods'
    });
});

app.post('/complex', (req, res) => {
  res
    .status(201)
    .set('Content-Type', 'application/json')
    .set('X-Request-ID', '12345')
    .cookie('created', 'true')
    .json({
      id: 1,
      message: 'Kompleksny response'
    });
});
```

### Krok 9: Warunkowe response

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// WARUNKOWE RESPONSE
// ========================================

const users = [
  { id: 1, name: 'Alice', role: 'admin' },
  { id: 2, name: 'Bob', role: 'user' },
  { id: 3, name: 'Charlie', role: 'user' }
];

app.get('/users/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const user = users.find(u => u.id === id);

  if (!user) {
    return res.status(404).json({
      status: 'error',
      message: `User ${id} not found`
    });
  }

  res.json({
    status: 'success',
    data: user
  });
});

app.post('/login', (req, res) => {
  const { username, password } = req.body;

  if (!username || !password) {
    return res.status(400).json({
      status: 'error',
      message: 'Username and password required'
    });
  }

  if (password !== 'secret') {
    return res.status(401).json({
      status: 'error',
      message: 'Invalid credentials'
    });
  }

  res.json({
    status: 'success',
    message: 'Login successful',
    token: 'abc123xyz'
  });
});
```

## 6. KOD DO SKOPIOWANIA

### Kompletny Response Handler

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Helper - consistent response
function sendSuccess(res, data, statusCode = 200) {
  res.status(statusCode).json({
    status: 'success',
    data
  });
}

function sendError(res, message, statusCode = 400) {
  res.status(statusCode).json({
    status: 'error',
    message
  });
}

// Usage
app.get('/users/:id', (req, res) => {
  const user = { id: req.params.id, name: 'John' };
  sendSuccess(res, user);
});

app.post('/users', (req, res) => {
  if (!req.body.name) {
    return sendError(res, 'Name required', 400);
  }
  sendSuccess(res, { id: 1, ...req.body }, 201);
});

app.listen(3000);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Różne statuses

Stwórz API które zwraca:
- 200 dla GET
- 201 dla POST
- 404 gdy nie znaleziono
- 400 dla błędnych danych

### Ćwiczenie 2: Headers

Dodaj custom headers do każdego response:
- X-API-Version: 1.0
- X-Response-Time: 123ms

### Ćwiczenie 3: Cookies

Stwórz `/login` which sets cookie `sessionId`

## 8. CZĘSTE BŁĘDY

### Błąd 1: res.send() lub res.json() dwa razy

```javascript
// ❌ BŁĄD
app.get('/test', (req, res) => {
  res.json({ message: 'test' });
  res.send('extra');  // Błąd!
});

// ✅ DOBRZE
app.get('/test', (req, res) => {
  res.json({ message: 'test' });  // Tylko jeden!
});
```

### Błąd 2: Zapomnienie return

```javascript
// ❌ BŁĄD
app.post('/test', (req, res) => {
  if (!req.body.name) {
    res.status(400).json({ error: 'Name required' });
  }
  // Kod dalej się wykonuje!
  res.json({ success: true });
});

// ✅ DOBRZE
app.post('/test', (req, res) => {
  if (!req.body.name) {
    return res.status(400).json({ error: 'Name required' });
  }
  res.json({ success: true });
});
```

### Błąd 3: Brakuje Content-Type

```javascript
// ❌ Może być problem
res.send('<?xml ?>');

// ✅ DOBRZE
res.set('Content-Type', 'application/xml').send('<?xml ?>');
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ res.send(), res.json(), res.end()  
✅ Status codes (200, 201, 400, 404, 500)  
✅ Headers - set, get  
✅ Cookies - set, clear  
✅ Redirect  
✅ Łańcuchowanie methods  
✅ Warunkowe response  

## 10. NASTĘPNA LEKCJA

**Lekcja 7.4: Sesja praktyczna**
- Pełne CRUD API
- Proper error handling
- Response standardization
- Testowanie w Postmanie

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7