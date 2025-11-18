# TYDZIEŃ 8 - DZIEŃ 5-6: Obsługa błędów i pliki statyczne

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Serwować pliki statyczne (HTML, CSS, JS)
- Implementować 404 handler
- Tworzyć global error handler
- Obsługiwać różne typy błędów
- Delegować do plików HTML

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Projekt Express ✅
- Przeglądarka internetowa ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 express.static()

```javascript
// Serwuj pliki z folderu public
app.use(express.static('public'));

// Teraz dostępne są:
// /public/index.html → http://localhost:3000/index.html
// /public/style.css → http://localhost:3000/style.css
// /public/script.js → http://localhost:3000/script.js
```

### 4.2 Error Handling

```javascript
// 1. Zwykły endpoint - error
app.get('/error', (req, res, next) => {
  next(new Error('Coś poszło nie tak'));
});

// 2. Error middleware (4 parametry!)
app.use((err, req, res, next) => {
  res.status(500).json({ error: err.message });
});

// 3. Sync errors - try/catch
try {
  // coś
} catch (err) {
  next(err);
}
```

### 4.3 404 Handler

```javascript
// ZAWSZE na końcu!
app.use((req, res) => {
  res.status(404).json({ error: 'Route not found' });
});
```

## 5. KROK PO KROKU

### Krok 1: Setup Static Files

```bash
# Stwórz strukturę
mkdir -p project/public/{css,js}

# Pliki
touch public/index.html
touch public/css/style.css
touch public/js/app.js

cd project
npm init -y
npm install express
npm install -D nodemon
```

### Krok 2: HTML

**Plik: `public/index.html`**

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Express + Static Files</title>
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>
  <div class="container">
    <h1>🚀 Witaj w Express!</h1>
    
    <section class="api-section">
      <h2>API Testing</h2>
      
      <div class="input-group">
        <input 
          type="text" 
          id="userId" 
          placeholder="User ID"
          value="1"
        >
        <button onclick="getUser()">Get User</button>
      </div>
      
      <div id="result" class="result"></div>
    </section>
    
    <section class="about">
      <h2>O Aplikacji</h2>
      <p>To jest przykład Express.js z:</p>
      <ul>
        <li>Static files (HTML, CSS, JS)</li>
        <li>REST API</li>
        <li>Error handling</li>
      </ul>
    </section>
  </div>

  <script src="/js/app.js"></script>
</body>
</html>
```

### Krok 3: CSS

**Plik: `public/css/style.css`**

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  padding: 20px;
}

.container {
  max-width: 600px;
  margin: 0 auto;
  background: white;
  border-radius: 10px;
  padding: 30px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

h1 {
  color: #333;
  margin-bottom: 30px;
  text-align: center;
}

h2 {
  color: #667eea;
  margin-top: 20px;
  margin-bottom: 15px;
  font-size: 1.3em;
}

.api-section {
  background: #f5f5f5;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 14px;
}

button {
  padding: 10px 20px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.3s;
}

button:hover {
  background: #764ba2;
}

.result {
  background: white;
  padding: 15px;
  border-radius: 5px;
  border: 1px solid #ddd;
  margin-top: 10px;
  max-height: 300px;
  overflow-y: auto;
}

.result.empty {
  color: #999;
  font-style: italic;
}

.result.error {
  color: #d32f2f;
  background: #ffebee;
}

.result.success {
  color: #388e3c;
  background: #e8f5e9;
}

pre {
  background: #f5f5f5;
  padding: 10px;
  border-radius: 5px;
  overflow-x: auto;
  font-size: 12px;
}

.about {
  background: #e3f2fd;
  padding: 15px;
  border-radius: 8px;
  border-left: 4px solid #667eea;
}

.about ul {
  margin-left: 20px;
}

.about li {
  margin-bottom: 8px;
}
```

### Krok 4: JavaScript

**Plik: `public/js/app.js`**

```javascript
// Funkcja do pobierania usera
async function getUser() {
  const userId = document.getElementById('userId').value;
  
  if (!userId) {
    showError('Wpisz ID użytkownika');
    return;
  }
  
  try {
    const response = await fetch(`/api/users/${userId}`);
    const data = await response.json();
    
    if (!response.ok) {
      showError(data.message || 'Error');
      return;
    }
    
    showResult(data);
  } catch (error) {
    showError(error.message);
  }
}

function showResult(data) {
  const result = document.getElementById('result');
  result.className = 'result success';
  result.innerHTML = `
    <strong>✅ User Found:</strong>
    <pre>${JSON.stringify(data, null, 2)}</pre>
  `;
}

function showError(message) {
  const result = document.getElementById('result');
  result.className = 'result error';
  result.innerHTML = `<strong>❌ Error:</strong> ${message}`;
}

// Testuj API on page load
document.addEventListener('DOMContentLoaded', () => {
  console.log('Page loaded');
  console.log('Try: GET /api/users');
});
```

### Krok 5: Express App

**Plik: `app.js`**

```javascript
const express = require('express');
const path = require('path');

const app = express();
const PORT = 3000;

// ========================================
// MIDDLEWARE
// ========================================

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Serwuj pliki statyczne z folderu public
app.use(express.static('public'));

console.log('📁 Serving static files from:', path.join(__dirname, 'public'));

// ========================================
// LOGGING MIDDLEWARE
// ========================================

app.use((req, res, next) => {
  console.log(`[${new Date().toISOString()}] ${req.method} ${req.path}`);
  next();
});

// ========================================
// API ROUTES
// ========================================

const users = [
  { id: 1, name: 'John Doe', email: 'john@example.com' },
  { id: 2, name: 'Jane Smith', email: 'jane@example.com' },
  { id: 3, name: 'Bob Johnson', email: 'bob@example.com' }
];

// GET /api/users
app.get('/api/users', (req, res) => {
  res.json({
    status: 'success',
    data: users
  });
});

// GET /api/users/:id
app.get('/api/users/:id', (req, res, next) => {
  try {
    const id = parseInt(req.params.id);
    const user = users.find(u => u.id === id);
    
    if (!user) {
      const error = new Error('User not found');
      error.status = 404;
      throw error;
    }
    
    res.json({
      status: 'success',
      data: user
    });
  } catch (err) {
    next(err);
  }
});

// ========================================
// 404 HANDLER
// ========================================

app.use((req, res) => {
  res.status(404).json({
    status: 'error',
    message: 'Route not found',
    path: req.path
  });
});

// ========================================
// ERROR HANDLER
// ========================================

app.use((err, req, res, next) => {
  const status = err.status || 500;
  const message = err.message || 'Internal server error';
  
  console.error(`❌ Error [${status}]: ${message}`);
  
  res.status(status).json({
    status: 'error',
    message: message,
    ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
  });
});

// ========================================
// SERVER
// ========================================

app.listen(PORT, () => {
  console.log(`
╔════════════════════════════════════╗
║  🚀 Express Server Starting...     ║
╠════════════════════════════════════╣
║  📍 http://localhost:${PORT}
║  🌐 Static files enabled
║  🔌 API available at /api
╚════════════════════════════════════╝
  `);
});
```

### Krok 6: package.json

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^4.18.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

### Krok 7: Uruchomienie

```bash
npm run dev

# Output:
# ╔════════════════════════════════════╗
# ║  🚀 Express Server Starting...     ║
# ╠════════════════════════════════════╣
# ║  📍 http://localhost:3000
# ║  🌐 Static files enabled
# ║  🔌 API available at /api
# ╚════════════════════════════════════╝
```

**Odwiedź:** http://localhost:3000

### Krok 8: Dodaj Custom Error Class

**Plik: `app.js`** - Dodaj:

```javascript
// Custom error class
class AppError extends Error {
  constructor(message, status = 500) {
    super(message);
    this.status = status;
  }
}

// Użycie
app.get('/api/test', (req, res, next) => {
  next(new AppError('This is a test error', 400));
});
```

### Krok 9: Serwuj SPA (Single Page App)

**Plik: `app.js`** - Na końcu routes:

```javascript
// Fallback do index.html dla wszystkich tras
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});
```

### Krok 10: Multiple Static Folders

**Plik: `app.js`** - Zmień:

```javascript
// Serwuj z wielu folderów
app.use(express.static('public'));
app.use(express.static('downloads'));
app.use('/static', express.static('static'));

// Teraz dostępne:
// /public/file.txt → http://localhost:3000/file.txt
// /downloads/app.zip → http://localhost:3000/app.zip
// /static/img.jpg → http://localhost:3000/static/img.jpg
```

## 6. KOD DO SKOPIOWANIA

### Struktura Projektu

```
project/
├── app.js
├── package.json
├── public/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
└── downloads/
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Static Files

1. Stwórz folder `public`
2. Dodaj `index.html`, `style.css`, `script.js`
3. Serwuj pliki z `express.static()`

### Ćwiczenie 2: Error Handling

1. Stwórz custom error class
2. Throw errors z różnymi statusami
3. Obsłużyć w error middleware

### Ćwiczenie 3: SPA Fallback

Konfiguruj aby wszystkie niezdefiniowane trasy wracały do `index.html`

## 8. CZĘSTE BŁĘDY

### Błąd 1: express.static() w złym miejscu

```javascript
// ❌ BŁĄD - po route handleach
app.get('/test', ...);
app.use(express.static('public'));  // Może nie działać!

// ✅ DOBRZE - na początku
app.use(express.static('public'));
app.get('/test', ...);
```

### Błąd 2: Ścieżka do pliku

```javascript
// ❌ BŁĄD - relatywna ścieżka
app.use(express.static('./public'));

// ✅ DOBRZE - absolutna ścieżka
const path = require('path');
app.use(express.static(path.join(__dirname, 'public')));
```

### Błąd 3: Brakuje error parametru

```javascript
// ❌ BŁĄD - tylko 3 parametry
app.use((err, req, res) => {});

// ✅ DOBRZE - 4 parametry dla error handler
app.use((err, req, res, next) => {});
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ express.static() - serwowanie plików  
✅ HTML, CSS, JavaScript w public folder  
✅ 404 handler  
✅ Global error handler  
✅ Custom error classes  
✅ Multiple static folders  

## 10. NASTĘPNA LEKCJA

**Lekcja 8.4: Sesja praktyczna**
- Pełny projekt z routerami i middleware
- Static frontend + API backend
- Error handling
- Testing

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7