# TYDZIEŃ 8 - DZIEŃ 7: Sesja praktyczna - Professional API

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Budować professional backend
- Łączyć middleware, routing, controllers
- Serwować frontend
- Obsługiwać błędy profesjonalnie
- Tworzyć skalowaną architekturę

## 2. CZAS POTRZEBNY

**65 minut** (60 min kodowanie + 5 min testowanie)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Postman ✅
- Przeglądarka ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Professional Architecture

```
project/
├── app.js                 (entry point)
├── config.js              (configuration)
├── routes/
│   ├── index.js
│   ├── users.js
│   └── products.js
├── controllers/
│   ├── userController.js
│   └── productController.js
├── middleware/
│   ├── auth.js
│   ├── errorHandler.js
│   └── logger.js
├── utils/
│   ├── response.js
│   └── errors.js
├── models/
│   ├── User.js
│   └── Product.js
├── public/
│   ├── index.html
│   └── css/
├── package.json
└── .env
```

### 4.2 Error Handling Pattern

```
Route Handler
  ↓ (try/catch)
Controller
  ↓ (throw error)
Error Middleware
  ↓
Client (JSON response)
```

## 5. KROK PO KROKU

### Projekt: E-commerce API + Frontend

Pełna aplikacja z produktami i koszykiem

### Krok 1: Setup

```bash
mkdir ecommerce-app
cd ecommerce-app

npm init -y
npm install express cors
npm install -D nodemon

mkdir -p routes controllers middleware utils models public/{css,js}

code .
```

### Krok 2: Utils - Helpers

**Plik: `utils/response.js`**

```javascript
class Response {
  static success(res, data, message = 'Success', status = 200) {
    return res.status(status).json({
      status: 'success',
      message,
      data,
      timestamp: new Date().toISOString()
    });
  }

  static error(res, message = 'Error', status = 400) {
    return res.status(status).json({
      status: 'error',
      message,
      timestamp: new Date().toISOString()
    });
  }

  static created(res, data) {
    return this.success(res, data, 'Created successfully', 201);
  }

  static notFound(res, message = 'Not found') {
    return this.error(res, message, 404);
  }

  static unauthorized(res) {
    return this.error(res, 'Unauthorized', 401);
  }

  static serverError(res, err) {
    console.error('❌ Server error:', err.message);
    return this.error(res, 'Internal server error', 500);
  }
}

module.exports = Response;
```

**Plik: `utils/errors.js`**

```javascript
class AppError extends Error {
  constructor(message, status = 500) {
    super(message);
    this.status = status;
  }
}

module.exports = AppError;
```

### Krok 3: Middleware

**Plik: `middleware/logger.js`**

```javascript
const logger = (req, res, next) => {
  const start = Date.now();
  
  res.on('finish', () => {
    const duration = Date.now() - start;
    const status = res.statusCode >= 400 ? '❌' : '✅';
    
    console.log(
      `${status} [${new Date().toISOString()}] ` +
      `${req.method} ${req.path} - ` +
      `${res.statusCode} (${duration}ms)`
    );
  });
  
  next();
};

module.exports = logger;
```

**Plik: `middleware/auth.js`**

```javascript
const AppError = require('../utils/errors');
const Response = require('../utils/response');

// Symuluj token
const VALID_TOKEN = 'super-secret-token-123';

const authenticate = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return Response.unauthorized(res);
  }
  
  if (token !== VALID_TOKEN) {
    return Response.unauthorized(res);
  }
  
  req.user = { id: 1, role: 'admin' };
  next();
};

module.exports = authenticate;
```

**Plik: `middleware/errorHandler.js`**

```javascript
const Response = require('../utils/response');
const AppError = require('../utils/errors');

const errorHandler = (err, req, res, next) => {
  if (err instanceof AppError) {
    return Response.error(res, err.message, err.status);
  }
  
  return Response.serverError(res, err);
};

module.exports = errorHandler;
```

### Krok 4: Models

**Plik: `models/Product.js`**

```javascript
class Product {
  static #products = [
    { id: 1, name: 'Laptop', price: 1200, stock: 5 },
    { id: 2, name: 'Mouse', price: 25, stock: 50 },
    { id: 3, name: 'Keyboard', price: 75, stock: 30 }
  ];

  static #nextId = 4;

  static getAll() {
    return this.#products;
  }

  static getById(id) {
    return this.#products.find(p => p.id === id);
  }

  static create(data) {
    const product = {
      id: this.#nextId++,
      ...data
    };
    this.#products.push(product);
    return product;
  }

  static update(id, data) {
    const product = this.getById(id);
    if (!product) return null;

    Object.assign(product, data);
    return product;
  }

  static delete(id) {
    const index = this.#products.findIndex(p => p.id === id);
    if (index === -1) return null;

    return this.#products.splice(index, 1)[0];
  }
}

module.exports = Product;
```

### Krok 5: Controllers

**Plik: `controllers/productController.js`**

```javascript
const Product = require('../models/Product');
const AppError = require('../utils/errors');

class ProductController {
  static getAll(req, res, next) {
    try {
      const products = Product.getAll();
      res.json({
        status: 'success',
        count: products.length,
        data: products
      });
    } catch (err) {
      next(err);
    }
  }

  static getById(req, res, next) {
    try {
      const id = parseInt(req.params.id);
      const product = Product.getById(id);

      if (!product) {
        throw new AppError('Product not found', 404);
      }

      res.json({
        status: 'success',
        data: product
      });
    } catch (err) {
      next(err);
    }
  }

  static create(req, res, next) {
    try {
      const { name, price, stock } = req.body;

      if (!name || price === undefined || stock === undefined) {
        throw new AppError('Name, price, and stock are required', 400);
      }

      if (price < 0 || stock < 0) {
        throw new AppError('Price and stock must be positive', 400);
      }

      const product = Product.create({ name, price, stock });

      res.status(201).json({
        status: 'success',
        message: 'Product created',
        data: product
      });
    } catch (err) {
      next(err);
    }
  }

  static update(req, res, next) {
    try {
      const id = parseInt(req.params.id);
      const product = Product.getById(id);

      if (!product) {
        throw new AppError('Product not found', 404);
      }

      const updated = Product.update(id, req.body);

      res.json({
        status: 'success',
        message: 'Product updated',
        data: updated
      });
    } catch (err) {
      next(err);
    }
  }

  static delete(req, res, next) {
    try {
      const id = parseInt(req.params.id);
      const deleted = Product.delete(id);

      if (!deleted) {
        throw new AppError('Product not found', 404);
      }

      res.json({
        status: 'success',
        message: 'Product deleted',
        data: deleted
      });
    } catch (err) {
      next(err);
    }
  }

  static search(req, res, next) {
    try {
      const { q } = req.query;

      if (!q) {
        throw new AppError('Search query required', 400);
      }

      const products = Product.getAll().filter(p =>
        p.name.toLowerCase().includes(q.toLowerCase())
      );

      res.json({
        status: 'success',
        count: products.length,
        query: q,
        data: products
      });
    } catch (err) {
      next(err);
    }
  }
}

module.exports = ProductController;
```

### Krok 6: Routes

**Plik: `routes/products.js`**

```javascript
const express = require('express');
const ProductController = require('../controllers/productController');
const authenticate = require('../middleware/auth');

const router = express.Router();

// Public routes
router.get('/', ProductController.getAll);
router.get('/search', ProductController.search);
router.get('/:id', ProductController.getById);

// Protected routes
router.post('/', authenticate, ProductController.create);
router.put('/:id', authenticate, ProductController.update);
router.delete('/:id', authenticate, ProductController.delete);

module.exports = router;
```

**Plik: `routes/index.js`**

```javascript
const express = require('express');
const productRouter = require('./products');

const router = express.Router();

router.use('/products', productRouter);

module.exports = router;
```

### Krok 7: Frontend

**Plik: `public/index.html`**

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>E-commerce API</title>
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>
  <div class="container">
    <h1>🛍️ E-commerce Store</h1>

    <section class="products">
      <h2>Products</h2>
      <div id="productsList" class="products-grid"></div>
    </section>

    <section class="add-product">
      <h2>Add Product (Token required)</h2>
      <div class="form-group">
        <input type="text" id="name" placeholder="Product name">
        <input type="number" id="price" placeholder="Price">
        <input type="number" id="stock" placeholder="Stock">
        <input type="text" id="token" placeholder="Token" value="super-secret-token-123">
        <button onclick="addProduct()">Add</button>
      </div>
      <div id="message" class="message"></div>
    </section>
  </div>

  <script src="/js/app.js"></script>
</body>
</html>
```

**Plik: `public/css/style.css`**

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: #f5f5f5;
  padding: 20px;
}

.container {
  max-width: 1000px;
  margin: 0 auto;
  background: white;
  border-radius: 10px;
  padding: 30px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

h1 {
  color: #333;
  margin-bottom: 30px;
  text-align: center;
}

h2 {
  color: #666;
  margin-top: 25px;
  margin-bottom: 15px;
  font-size: 1.2em;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
  margin-bottom: 30px;
}

.product-card {
  background: #f9f9f9;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 15px;
  transition: box-shadow 0.3s;
}

.product-card:hover {
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.product-card h3 {
  color: #333;
  margin-bottom: 10px;
}

.product-price {
  font-size: 1.3em;
  color: #2ecc71;
  font-weight: bold;
}

.product-stock {
  color: #999;
  font-size: 0.9em;
  margin-top: 8px;
}

.form-group {
  display: flex;
  gap: 10px;
  margin-top: 15px;
}

input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

button {
  padding: 10px 20px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
}

button:hover {
  background: #2980b9;
}

.message {
  margin-top: 10px;
  padding: 10px;
  border-radius: 5px;
  display: none;
}

.message.success {
  background: #d4edda;
  color: #155724;
  display: block;
}

.message.error {
  background: #f8d7da;
  color: #721c24;
  display: block;
}

.add-product {
  background: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
  margin-top: 30px;
}
```

**Plik: `public/js/app.js`**

```javascript
const API_BASE = '/api/v1';

// Pobierz produkty
async function loadProducts() {
  try {
    const response = await fetch(`${API_BASE}/products`);
    const { data } = await response.json();

    const html = data.map(p => `
      <div class="product-card">
        <h3>${p.name}</h3>
        <div class="product-price">$${p.price}</div>
        <div class="product-stock">Stock: ${p.stock}</div>
      </div>
    `).join('');

    document.getElementById('productsList').innerHTML = html;
  } catch (err) {
    console.error('Error loading products:', err);
  }
}

// Dodaj produkt
async function addProduct() {
  const name = document.getElementById('name').value;
  const price = document.getElementById('price').value;
  const stock = document.getElementById('stock').value;
  const token = document.getElementById('token').value;

  if (!name || !price || !stock) {
    showMessage('All fields required', 'error');
    return;
  }

  try {
    const response = await fetch(`${API_BASE}/products`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token}`
      },
      body: JSON.stringify({
        name: name,
        price: parseInt(price),
        stock: parseInt(stock)
      })
    });

    const result = await response.json();

    if (!response.ok) {
      throw new Error(result.message);
    }

    showMessage('✅ Product added!', 'success');
    document.getElementById('name').value = '';
    document.getElementById('price').value = '';
    document.getElementById('stock').value = '';
    
    loadProducts();
  } catch (err) {
    showMessage('❌ ' + err.message, 'error');
  }
}

function showMessage(msg, type) {
  const elem = document.getElementById('message');
  elem.textContent = msg;
  elem.className = 'message ' + type;
}

// Load on page load
document.addEventListener('DOMContentLoaded', loadProducts);
```

### Krok 8: Main App

**Plik: `app.js`**

```javascript
const express = require('express');
const path = require('path');
const apiRouter = require('./routes');
const logger = require('./middleware/logger');
const errorHandler = require('./middleware/errorHandler');

const app = express();
const PORT = process.env.PORT || 3000;

// ========================================
// MIDDLEWARE
// ========================================

app.use(express.json());
app.use(express.urlencoded({ extended: true }));
app.use(logger);

// Static files
app.use(express.static(path.join(__dirname, 'public')));

// ========================================
// ROUTES
// ========================================

app.use('/api/v1', apiRouter);

// ========================================
// ERROR HANDLERS
// ========================================

// 404
app.use((req, res) => {
  res.status(404).json({
    status: 'error',
    message: 'Route not found'
  });
});

// Error handler
app.use(errorHandler);

// ========================================
// SERVER
// ========================================

app.listen(PORT, () => {
  console.log(`
╔════════════════════════════════════╗
║  🛍️ E-commerce API                 ║
╠════════════════════════════════════╣
║  📍 http://localhost:${PORT}
║  🔌 API: /api/v1
║  🌐 Frontend: http://localhost:${PORT}
║  🔐 Token: super-secret-token-123
╚════════════════════════════════════╝
  `);
});
```

### Krok 9: package.json

```json
{
  "name": "ecommerce-api",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^4.18.0",
    "cors": "^2.8.5"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

### Krok 10: Uruchomienie

```bash
npm run dev

# Output:
# ╔════════════════════════════════════╗
# ║  🛍️ E-commerce API                 ║
# ╠════════════════════════════════════╣
# ║  📍 http://localhost:3000
# ║  🔌 API: /api/v1
# ║  🌐 Frontend: http://localhost:3000
# ║  🔐 Token: super-secret-token-123
# ╚════════════════════════════════════╝
```

**Odwiedź:** http://localhost:3000

## 6. TESTOWANIE

### W Postmanie:

```
GET /api/v1/products
GET /api/v1/products/1
GET /api/v1/products/search?q=laptop

POST /api/v1/products
Header: Authorization: Bearer super-secret-token-123
Body: {"name": "Monitor", "price": 300, "stock": 10}
```

## 7. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 8:

**Lekcja 8.1:**
✅ Middleware - (req, res, next)
✅ Application & Router-level
✅ Error-handling middleware

**Lekcja 8.2:**
✅ express.Router()
✅ Modularna struktura
✅ Controllers
✅ MVC pattern

**Lekcja 8.3:**
✅ express.static() - pliki
✅ 404 handler
✅ Error handler

**Lekcja 8.4 (dzisiaj):**
✅ Professional architecture
✅ Frontend + Backend
✅ Error handling
✅ Skalowalna aplikacja

## 8. NASTĘPNA LEKCJA

**TYDZIEŃ 9: Bazy danych - MongoDB i Mongoose**

---

**Godzina**: 65 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 8 - MIDDLEWARE OPANOWANY!

---

**Gratulacje! Opanowałeś Express middleware i architekturę!** 🎉