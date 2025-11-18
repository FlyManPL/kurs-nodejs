# TYDZIEŃ 12 - DZIEŃ 5-6: Error Handling i Logging

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć custom error classes
- Obsługiwać błędy w Express
- Implementować globalne error handling
- Logować eventy i błędy
- Używać Winston do logowania

## 2. CZAS POTRZEBNY

**55 minut** (10 min teoria + 45 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Express ✅
- Winston (npm install winston) ✅
- Morgan (npm install morgan) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Error Types

```javascript
// Syntax errors - parse time
const x = { a: };  // ❌ SyntaxError

// Runtime errors - wykonywanie
console.log(x.y.z);  // ❌ TypeError: Cannot read property 'z' of undefined

// Custom errors - business logic
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = 'ValidationError';
    this.statusCode = 400;
  }
}
```

### 4.2 Try/Catch Pattern

```javascript
async (req, res) => {
  try {
    // Może throw error
    const result = await someOperation();
    res.json(result);
  } catch (err) {
    // Handle error
    res.status(500).json({ error: err.message });
  }
}
```

### 4.3 Logging Levels

```
ERROR   (0) - Błędy
WARN    (1) - Ostrzeżenia
INFO    (2) - Informacje
HTTP    (3) - HTTP requests
DEBUG   (4) - Debug info
VERBOSE (5) - Szczegóły
```

## 5. KROK PO KROKU

### Krok 1: Custom Error Classes

**Plik: `utils/errors.js`**

```javascript
// ========================================
// BASE ERROR CLASS
// ========================================
class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.name = this.constructor.name;
    this.statusCode = statusCode;
    
    // Stack trace
    Error.captureStackTrace(this, this.constructor);
  }
  
  toJSON() {
    return {
      name: this.name,
      message: this.message,
      statusCode: this.statusCode
    };
  }
}

// ========================================
// CUSTOM ERROR TYPES
// ========================================

class ValidationError extends AppError {
  constructor(message, field = null) {
    super(message, 400);
    this.field = field;
  }
}

class NotFoundError extends AppError {
  constructor(resource = 'Resource') {
    super(`${resource} not found`, 404);
  }
}

class UnauthorizedError extends AppError {
  constructor(message = 'Unauthorized') {
    super(message, 401);
  }
}

class ForbiddenError extends AppError {
  constructor(message = 'Forbidden') {
    super(message, 403);
  }
}

class ConflictError extends AppError {
  constructor(message) {
    super(message, 409);
  }
}

class InternalError extends AppError {
  constructor(message = 'Internal Server Error') {
    super(message, 500);
  }
}

module.exports = {
  AppError,
  ValidationError,
  NotFoundError,
  UnauthorizedError,
  ForbiddenError,
  ConflictError,
  InternalError
};
```

### Krok 2: Global Error Handler

**Plik: `middleware/errorHandler.js`**

```javascript
const logger = require('../utils/logger');
const { AppError } = require('../utils/errors');

// ========================================
// ERROR HANDLER MIDDLEWARE
// ========================================
const errorHandler = (err, req, res, next) => {
  // Ustaw domyślne wartości
  err.statusCode = err.statusCode || 500;
  err.message = err.message || 'Internal Server Error';
  
  // ========================================
  // LOG ERROR
  // ========================================
  logger.error({
    message: err.message,
    statusCode: err.statusCode,
    path: req.path,
    method: req.method,
    stack: err.stack
  });
  
  // ========================================
  // MONGOOSE VALIDATION ERROR
  // ========================================
  if (err.name === 'ValidationError') {
    const errors = Object.values(err.errors).map(e => ({
      field: e.path,
      message: e.message
    }));
    
    return res.status(400).json({
      status: 'validation_error',
      errors
    });
  }
  
  // ========================================
  // MONGOOSE DUPLICATE KEY ERROR
  // ========================================
  if (err.code === 11000) {
    const field = Object.keys(err.keyPattern)[0];
    return res.status(409).json({
      status: 'error',
      message: `${field} already exists`
    });
  }
  
  // ========================================
  // MONGOOSE CAST ERROR
  // ========================================
  if (err.name === 'CastError') {
    return res.status(400).json({
      status: 'error',
      message: 'Invalid ID format'
    });
  }
  
  // ========================================
  // JWT ERRORS
  // ========================================
  if (err.name === 'JsonWebTokenError') {
    return res.status(401).json({
      status: 'error',
      message: 'Invalid token'
    });
  }
  
  if (err.name === 'TokenExpiredError') {
    return res.status(401).json({
      status: 'error',
      message: 'Token expired'
    });
  }
  
  // ========================================
  // CUSTOM APP ERRORS
  // ========================================
  if (err instanceof AppError) {
    return res.status(err.statusCode).json({
      status: 'error',
      message: err.message
    });
  }
  
  // ========================================
  // UNKNOWN ERRORS
  // ========================================
  res.status(err.statusCode).json({
    status: 'error',
    message: process.env.NODE_ENV === 'production' 
      ? 'Internal Server Error'
      : err.message,
    ...(process.env.NODE_ENV === 'development' && {
      stack: err.stack
    })
  });
};

module.exports = errorHandler;
```

### Krok 3: Winston Logger

**Plik: `utils/logger.js`**

```javascript
const winston = require('winston');
const path = require('path');

// ========================================
// LOG LEVELS
// ========================================
const levels = {
  error: 0,
  warn: 1,
  info: 2,
  http: 3,
  debug: 4
};

// ========================================
// COLORS
// ========================================
const colors = {
  error: 'red',
  warn: 'yellow',
  info: 'green',
  http: 'magenta',
  debug: 'white'
};

winston.addColors(colors);

// ========================================
// FORMAT
// ========================================
const format = winston.format.combine(
  winston.format.timestamp({ format: 'YYYY-MM-DD HH:mm:ss:ms' }),
  winston.format.colorize({ all: true }),
  winston.format.printf(
    (info) => `${info.timestamp} ${info.level}: ${info.message}`
  )
);

// ========================================
// TRANSPORTS
// ========================================
const transports = [
  // Console output
  new winston.transports.Console(),
  
  // Error log file
  new winston.transports.File({
    filename: path.join(__dirname, '../logs/error.log'),
    level: 'error',
    format: winston.format.uncolorize()
  }),
  
  // All logs file
  new winston.transports.File({
    filename: path.join(__dirname, '../logs/all.log'),
    format: winston.format.uncolorize()
  })
];

// ========================================
// CREATE LOGGER
// ========================================
const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'debug',
  levels,
  format,
  transports
});

module.exports = logger;
```

### Krok 4: Morgan Middleware

**Plik: `middleware/morgan.js`**

```javascript
const morgan = require('morgan');
const logger = require('../utils/logger');

// ========================================
// CUSTOM MORGAN FORMAT
// ========================================
const morganFormat = ':method :url :status :res[content-length] - :response-time ms';

// ========================================
// STREAM FOR MORGAN
// ========================================
const stream = {
  write: (message) => logger.http(message.trim())
};

// ========================================
// SKIP FUNCTION
// ========================================
const skip = () => {
  const env = process.env.NODE_ENV || 'development';
  return env !== 'development';
};

module.exports = morgan(morganFormat, { stream, skip });
```

### Krok 5: Async Error Wrapper

**Plik: `utils/asyncHandler.js`**

```javascript
// ========================================
// WRAPPER DLA ASYNC FUNCTIONS
// ========================================
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

module.exports = asyncHandler;
```

**Użycie:**

```javascript
const { asyncHandler } = require('../utils/asyncHandler');
const { NotFoundError } = require('../utils/errors');

router.get('/users/:id', asyncHandler(async (req, res, next) => {
  const user = await User.findById(req.params.id);
  
  if (!user) {
    throw new NotFoundError('User');  // ← Catch do error handler!
  }
  
  res.json(user);
}));
```

### Krok 6: Logger w Controllers

**Plik: `controllers/userController.js`**

```javascript
const logger = require('../utils/logger');
const { ValidationError, NotFoundError } = require('../utils/errors');

exports.createUser = async (req, res, next) => {
  try {
    const { name, email } = req.body;
    
    // Validation
    if (!name || !email) {
      logger.warn(`Invalid user data: ${JSON.stringify(req.body)}`);
      throw new ValidationError('Name and email required');
    }
    
    // Create
    const user = await User.create({ name, email });
    
    // Log success
    logger.info(`User created: ${user._id}`);
    
    res.status(201).json(user);
  } catch (err) {
    next(err);
  }
};

exports.getUserById = async (req, res, next) => {
  try {
    const user = await User.findById(req.params.id);
    
    if (!user) {
      logger.warn(`User not found: ${req.params.id}`);
      throw new NotFoundError('User');
    }
    
    logger.debug(`User retrieved: ${user._id}`);
    res.json(user);
  } catch (err) {
    next(err);
  }
};
```

### Krok 7: Express App Setup

**Plik: `app.js`**

```javascript
const express = require('express');
const mongoose = require('mongoose');
const morganMiddleware = require('./middleware/morgan');
const errorHandler = require('./middleware/errorHandler');
const logger = require('./utils/logger');

const app = express();

// ========================================
// MIDDLEWARE
// ========================================
app.use(express.json());
app.use(morganMiddleware);

// ========================================
// DATABASE
// ========================================
mongoose.connect(process.env.MONGODB_URI)
  .then(() => logger.info('MongoDB connected'))
  .catch(err => logger.error(`DB error: ${err.message}`));

// ========================================
// ROUTES
// ========================================
app.use('/api/users', require('./routes/users'));

// ========================================
// 404 HANDLER
// ========================================
app.use((req, res, next) => {
  logger.warn(`404: ${req.method} ${req.path}`);
  res.status(404).json({
    status: 'error',
    message: 'Route not found'
  });
});

// ========================================
// ERROR HANDLER (LAST!)
// ========================================
app.use(errorHandler);

module.exports = app;
```

### Krok 8: Log Files

```bash
# Create logs directory
mkdir logs

# Files created:
# logs/error.log  - Only errors
# logs/all.log    - All logs
```

### Krok 9: Logging Best Practices

```javascript
// ✅ GOOD
logger.info('User created', { userId: user._id, email: user.email });
logger.error('Database connection failed', { error: err.message });

// ❌ BAD
logger.info('stuff happened');
logger.debug('x is ' + x);  // Use structured logging
```

### Krok 10: Environment-specific Logging

**Plik: `.env`**

```env
LOG_LEVEL=debug          # development
# LOG_LEVEL=warn         # production
```

**Plik: `utils/logger.js`** - Update:

```javascript
// Use LOG_LEVEL from .env
const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  // ...
});
```

## 6. KOD DO SKOPIOWANIA

### Kompletny Error + Logger Setup

```javascript
// utils/errors.js
class AppError extends Error {
  constructor(message, statusCode = 500) {
    super(message);
    this.statusCode = statusCode;
  }
}

// middleware/errorHandler.js
const errorHandler = (err, req, res, next) => {
  res.status(err.statusCode || 500).json({
    status: 'error',
    message: err.message
  });
};

// app.js
app.use(errorHandler);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Custom Errors

1. Stwórz 3+ error types
2. Throw w controllersach
3. Test error messages

### Ćwiczenie 2: Global Error Handler

1. Implementuj error handler
2. Testuj różne error types
3. Sprawdź HTTP status

### Ćwiczenie 3: Logging

1. Dodaj logger
2. Zaloguj all operations
3. Check log files

## 8. CZĘSTE BŁĘDY

### Błąd 1: Error handler nie last

```javascript
// ❌ BŁĄD - error handler musi być ostatni
app.use(errorHandler);
app.use('/api', routes);

// ✅ DOBRZE
app.use('/api', routes);
app.use(errorHandler);
```

### Błąd 2: Zapomnienie next(err)

```javascript
// ❌ BŁĄD - error nie przejdzie do handlera
try {
  // ...
} catch (err) {
  res.status(500).json(err);  // Nie trafia do middleware!
}

// ✅ DOBRZE
try {
  // ...
} catch (err) {
  next(err);  // → error handler middleware
}
```

### Błąd 3: Log levels nie skonfigurowany

```javascript
// ❌ BŁĄD - loguje wszystko
logger.debug('Very detailed');  // Zawsze pokazane

// ✅ DOBRZE - respektuje LOG_LEVEL
logger.debug();  // Hidden jeśli LOG_LEVEL=info
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Custom error classes  
✅ Global error handling  
✅ Winston logging  
✅ Morgan HTTP logging  
✅ Structured logging  

## 10. NASTĘPNA LEKCJA

**Lekcja 12.4: Sesja praktyczna**
- Integration testing
- Pełny test suite
- Production deployment

---

**Godzina**: 55 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7