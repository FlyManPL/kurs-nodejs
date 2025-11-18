# TYDZIEŃ 7 - DZIEŃ 3-4: Routing i parametry

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Definiować różne typy tras
- Pracować z path parametrami
- Pracować z query parametrami
- Używać wildcard routes
- Pracować z regex routes

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Postman do testowania ✅
- Projekt Express z lekcji 7.1 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Path Parametry

```javascript
// :id to path parametr
app.get('/users/:id', (req, res) => {
  const id = req.params.id;  // dostęp do id
});

// Wiele parametrów
app.get('/users/:userId/posts/:postId', (req, res) => {
  const userId = req.params.userId;
  const postId = req.params.postId;
});
```

### 4.2 Query Parametry

```javascript
// ?sort=asc&limit=10 to query parametry
app.get('/items', (req, res) => {
  const sort = req.query.sort;    // 'asc'
  const limit = req.query.limit;  // '10'
});
```

**Różnica:**
```
Path:  /users/123          (dane w URL)
Query: /users?id=123       (opcjonalne filtry)
```

### 4.3 Wildcard Routes

```javascript
// * oznacza "cokolwiek"
app.get('/files/*', (req, res) => {
  // Łapie: /files/documents
  //        /files/images/photo.jpg
  //        /files/x/y/z
});
```

### 4.4 Regex Routes

```javascript
// Tylko liczby
app.get('/users/:id(\\d+)', (req, res) => {
  // /users/123 ✅
  // /users/abc ❌
});

// Alternatywa
app.get(/^\/users\/[0-9]+$/, (req, res) => {
  // Regex pattern
});
```

## 5. KROK PO KROKU

### Krok 1: Przygotuj projekt

```bash
# Utwórz nowy folder
mkdir express-routing
cd express-routing

npm init -y
npm install express
npm install -D nodemon

# Otwórz VSCode
code .
```

### Krok 2: package.json

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

### Krok 3: Path Parametry - Podstawy

**Plik: `app.js`**

```javascript
const express = require('express');
const app = express();
const PORT = 3000;

app.use(express.json());

// ========================================
// PATH PARAMETRY
// ========================================

// Pojedynczy parametr
app.get('/users/:id', (req, res) => {
  const id = req.params.id;
  res.json({
    message: `Szukam użytkownika o ID: ${id}`,
    userId: id
  });
});

// http://localhost:3000/users/123
// Output: { message: 'Szukam użytkownika o ID: 123', userId: '123' }

// Wiele parametrów
app.get('/users/:userId/posts/:postId', (req, res) => {
  const { userId, postId } = req.params;
  
  res.json({
    message: `Post #${postId} użytkownika #${userId}`,
    userId,
    postId
  });
});

// http://localhost:3000/users/5/posts/42
// Output: { message: 'Post #42 użytkownika #5', userId: '5', postId: '42' }

// Opcjonalne parametry (z ?)
app.get('/items/:id?', (req, res) => {
  if (req.params.id) {
    res.json({ message: `Item: ${req.params.id}` });
  } else {
    res.json({ message: 'Brak ID, zwracam wszystkie items' });
  }
});

// http://localhost:3000/items → Brak ID
// http://localhost:3000/items/99 → Item: 99

app.listen(PORT, () => {
  console.log(`🚀 Serwer na http://localhost:${PORT}`);
});
```

**Testuj:**
```bash
npm run dev

# W innym terminalu
curl http://localhost:3000/users/123
curl http://localhost:3000/users/5/posts/42
curl http://localhost:3000/items
curl http://localhost:3000/items/99
```

### Krok 4: Query Parametry

**Plik: `app.js`** - Rozszerz:

```javascript
// ========================================
// QUERY PARAMETRY
// ========================================

// Prosty query
app.get('/search', (req, res) => {
  const q = req.query.q;
  const limit = req.query.limit || 10;  // Domyślna wartość
  
  res.json({
    query: q,
    limit: parseInt(limit),
    message: `Szukasz: "${q}" (limit: ${limit} wyników)`
  });
});

// http://localhost:3000/search?q=express&limit=5
// Output: { query: 'express', limit: 5, message: '...' }

// Filtrowanie
app.get('/products', (req, res) => {
  const { category, minPrice, maxPrice, sort } = req.query;
  
  const filters = {};
  if (category) filters.category = category;
  if (minPrice) filters.minPrice = parseInt(minPrice);
  if (maxPrice) filters.maxPrice = parseInt(maxPrice);
  if (sort) filters.sort = sort;
  
  res.json({
    message: 'Filtrowanie produktów',
    filters
  });
});

// http://localhost:3000/products?category=electronics&minPrice=100&maxPrice=500&sort=price

// Paginacja
app.get('/posts', (req, res) => {
  const page = req.query.page || 1;
  const limit = req.query.limit || 10;
  const skip = (page - 1) * limit;
  
  res.json({
    page: parseInt(page),
    limit: parseInt(limit),
    skip: skip,
    message: `Strona ${page}, limit ${limit}, pomijanie ${skip} postów`
  });
});

// http://localhost:3000/posts?page=2&limit=20
```

### Krok 5: Połączenie Path + Query

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// PATH + QUERY
// ========================================

app.get('/users/:userId/posts', (req, res) => {
  const userId = req.params.userId;
  const sort = req.query.sort || 'desc';
  const limit = req.query.limit || 10;
  
  res.json({
    userId,
    message: `Posty użytkownika ${userId}`,
    sortBy: sort,
    limit: parseInt(limit)
  });
});

// http://localhost:3000/users/5/posts?sort=asc&limit=5
```

### Krok 6: Wildcard Routes

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// WILDCARD ROUTES
// ========================================

// Łapie wszystko co zaczyna się na /api/
app.get('/api/*', (req, res) => {
  res.json({
    message: 'API endpoint',
    path: req.params[0]  // Część zamiast *
  });
});

// http://localhost:3000/api/v1/users → path: 'v1/users'
// http://localhost:3000/api/v2/posts → path: 'v2/posts'

// Download dowolnego pliku
app.get('/download/*', (req, res) => {
  const file = req.params[0];
  res.json({
    message: `Pobieranie: ${file}`,
    file: file
  });
});

// http://localhost:3000/download/documents/report.pdf
```

### Krok 7: Regex Routes

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// REGEX ROUTES
// ========================================

// Tylko liczby w ID
app.get('/item/:id(\\d+)', (req, res) => {
  res.json({
    message: `Item o numerze: ${req.params.id}`,
    id: req.params.id
  });
});

// /item/123 ✅
// /item/abc ❌ (nie będzie matchować)

// Alternatywne ścieżki
app.get(/^\/status\/(active|inactive|pending)$/, (req, res) => {
  const status = req.params[0];
  res.json({
    status: status,
    message: `Status: ${status}`
  });
});

// /status/active ✅
// /status/inactive ✅
// /status/unknown ❌

// Dowolne znaki oprócz /
app.get('/docs/:page(\\w+)', (req, res) => {
  res.json({
    page: req.params.page,
    message: `Dokumentacja: ${req.params.page}`
  });
});

// /docs/getting-started ✅
// /docs/installation ✅
// /docs/some/deep ❌ (zawiera /)
```

### Krok 8: Priority Routes

**Plik: `app.js`** - Dodaj:

```javascript
// ========================================
// PRIORYTET ROUTES (Ważne!)
// ========================================

// Bardziej specificzne PIERWSZE
app.get('/users/me', (req, res) => {
  res.json({ message: 'To jesteś ty!' });
});

// Bardziej generyczne PÓŹNIEJ
app.get('/users/:id', (req, res) => {
  res.json({ message: `Użytkownik: ${req.params.id}` });
});

// /users/me → "To jesteś ty!"
// /users/123 → "Użytkownik: 123"

// ❌ Jeśli zrobimy odwrotnie, /users/me trafi w :id handler!
```

### Krok 9: Globalne testy

**Plik: `app.js`** - Dodaj na końcu:

```javascript
// 404 Handler
app.use((req, res) => {
  res.status(404).json({
    status: 'error',
    message: 'Ruta nie znaleziona',
    path: req.originalUrl
  });
});

app.listen(PORT, () => {
  console.log(`
🚀 Serwer na http://localhost:${PORT}

Testuj:
  GET /users/123
  GET /users/5/posts/42
  GET /search?q=express&limit=5
  GET /products?category=electronics
  GET /posts?page=2&limit=20
  GET /api/v1/something
  GET /item/456
  GET /users/me
  `);
});
```

## 6. KOD DO SKOPIOWANIA

### Kompletny routing - Template

```javascript
const express = require('express');
const app = express();

app.use(express.json());

// Path parametry
app.get('/api/v1/:resource/:id', (req, res) => {
  const { resource, id } = req.params;
  res.json({ resource, id });
});

// Query parametry
app.get('/api/v1/search', (req, res) => {
  const { q, limit, offset } = req.query;
  res.json({ q, limit: parseInt(limit) || 10, offset: parseInt(offset) || 0 });
});

// Path + Query
app.get('/api/v1/:resource', (req, res) => {
  const resource = req.params.resource;
  const { page = 1, limit = 10 } = req.query;
  
  res.json({
    resource,
    page: parseInt(page),
    limit: parseInt(limit)
  });
});

// Specificzny endpoint PRZED generycznym
app.get('/api/v1/:resource/export', (req, res) => {
  res.json({ message: 'Eksport' });
});

app.get('/api/v1/:resource/:id', (req, res) => {
  res.json({ resource: req.params.resource, id: req.params.id });
});

// 404
app.use((req, res) => {
  res.status(404).json({ message: 'Not found' });
});

app.listen(3000);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: User API

Stwórz routing dla:
- `GET /users/:id` - jeden user
- `GET /users` - wszyscy (z paginacją)
- `GET /users/:id/posts` - posty usera

### Ćwiczenie 2: Filtrowanie

Dodaj filtry query:
- `/products?category=X&minPrice=Y`
- `/items?sort=asc&limit=5`

### Ćwiczenie 3: Priority

Zdefiniuj routes gdzie:
- `/api/admin` (specificzne)
- `/api/:section` (generyczne)

## 8. CZĘSTE BŁĘDY

### Błąd 1: Parametr przed wildcardem

```javascript
// ❌ BŁĄD - Wildcard łapie wszystko
app.get('/*', (req, res) => {});
app.get('/users/:id', (req, res) => {});  // Nigdy nie zadziała!

// ✅ DOBRZE
app.get('/users/:id', (req, res) => {});  // Specifyczne
app.get('/*', (req, res) => {});          // Generyczne
```

### Błąd 2: Brakuje parseInt dla liczb

```javascript
// ❌ BŁĄD - limit to string!
const limit = req.query.limit;
const total = 100 / limit;  // NaN!

// ✅ DOBRZE
const limit = parseInt(req.query.limit) || 10;
const total = 100 / limit;  // OK
```

### Błąd 3: Zły regex

```javascript
// ❌ BŁĄD
app.get('/users/:id(\\d)', (req, res) => {});  // Tylko JEDNA cyfra!
// /users/123 nie będzie matchować!

// ✅ DOBRZE
app.get('/users/:id(\\d+)', (req, res) => {});  // Jedna+ cyfry
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Path parametry (:id, :userId)  
✅ Query parametry (?sort=asc)  
✅ Łączenie path + query  
✅ Wildcard routes (*)  
✅ Regex routes  
✅ Priorytet routes  
✅ Validation parametrów  

## 10. NASTĘPNA LEKCJA

**Lekcja 7.3: Response handling**
- `res.send()` vs `res.json()`
- Status codes
- Headers i cookies
- Redirect i download

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6