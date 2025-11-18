# TYDZIEŃ 13 - DZIEŃ 1-2: Zaawansowana walidacja (Joi + Yup)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Używać biblioteki Joi do walidacji
- Tworzyć schematy walidacji
- Implementować middleware walidacji
- Walidować request body
- Obsługiwać błędy walidacji

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- Express ✅
- Joi (npm install joi) ✅
- Postman ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Walidacja bez biblioteki

```javascript
// ❌ ŹRÓDŁE PODEJŚCIE - ręczna walidacja
if (!req.body.email) {
  return res.status(400).json({ error: 'Email required' });
}
if (!req.body.email.includes('@')) {
  return res.status(400).json({ error: 'Invalid email' });
}
if (req.body.age < 0 || req.body.age > 150) {
  return res.status(400).json({ error: 'Invalid age' });
}

// ✅ DOBRE PODEJŚCIE - biblioteka walidacji
const schema = Joi.object({
  email: Joi.string().email().required(),
  age: Joi.number().min(0).max(150)
});
```

### 4.2 Schemat walidacji

```javascript
const userSchema = Joi.object({
  // Wymagane pole
  name: Joi.string().required(),
  
  // Email z validacją
  email: Joi.string().email().required(),
  
  // Liczba z zakresem
  age: Joi.number().min(0).max(150),
  
  // String z minimalną i maksymalną długością
  password: Joi.string().min(6).max(30).required(),
  
  // Enum - tylko te wartości
  role: Joi.string().valid('user', 'admin'),
  
  // Array
  tags: Joi.array().items(Joi.string()),
  
  // Nested object
  address: Joi.object({
    street: Joi.string(),
    city: Joi.string(),
    zipCode: Joi.string().pattern(/^\d{5}$/)
  })
});
```

### 4.3 Error Messages

```javascript
const schema = Joi.object({
  email: Joi.string()
    .email()
    .required()
    .messages({
      'string.email': 'Please provide valid email',
      'any.required': 'Email is required'
    })
});
```

## 5. KROK PO KROKU

### Krok 1: Instalacja Joi

```bash
npm install joi
```

### Krok 2: Schematy walidacji

**Plik: `schemas/userSchema.js`**

```javascript
const Joi = require('joi');

const userRegistrationSchema = Joi.object({
  name: Joi.string()
    .min(2)
    .max(50)
    .required()
    .messages({
      'string.min': 'Name must be at least 2 characters',
      'string.max': 'Name cannot exceed 50 characters',
      'any.required': 'Name is required'
    }),
  
  email: Joi.string()
    .email()
    .required()
    .lowercase()
    .messages({
      'string.email': 'Please provide valid email address',
      'any.required': 'Email is required'
    }),
  
  password: Joi.string()
    .min(6)
    .max(30)
    .required()
    .pattern(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/)
    .messages({
      'string.min': 'Password must be at least 6 characters',
      'string.pattern.base': 'Password must have uppercase, lowercase, and digit',
      'any.required': 'Password is required'
    }),
  
  passwordConfirm: Joi.string()
    .valid(Joi.ref('password'))
    .required()
    .messages({
      'any.only': 'Passwords do not match'
    }),
  
  age: Joi.number()
    .min(0)
    .max(150)
    .messages({
      'number.min': 'Age cannot be negative',
      'number.max': 'Age seems unrealistic'
    }),
  
  role: Joi.string()
    .valid('user', 'admin', 'moderator')
    .default('user')
});

const userUpdateSchema = Joi.object({
  name: Joi.string().min(2).max(50),
  email: Joi.string().email().lowercase(),
  age: Joi.number().min(0).max(150),
  role: Joi.string().valid('user', 'admin', 'moderator')
}).min(1);  // At least 1 field required

module.exports = {
  userRegistrationSchema,
  userUpdateSchema
};
```

**Plik: `schemas/postSchema.js`**

```javascript
const Joi = require('joi');

const postCreateSchema = Joi.object({
  title: Joi.string()
    .min(5)
    .max(200)
    .required(),
  
  content: Joi.string()
    .min(20)
    .max(10000)
    .required(),
  
  tags: Joi.array()
    .items(Joi.string().max(20))
    .max(10)
    .default([]),
  
  published: Joi.boolean().default(false),
  
  category: Joi.string()
    .valid('tech', 'lifestyle', 'business')
    .required()
});

const postUpdateSchema = Joi.object({
  title: Joi.string().min(5).max(200),
  content: Joi.string().min(20).max(10000),
  tags: Joi.array().items(Joi.string()),
  published: Joi.boolean(),
  category: Joi.string().valid('tech', 'lifestyle', 'business')
}).min(1);

module.exports = {
  postCreateSchema,
  postUpdateSchema
};
```

### Krok 3: Middleware walidacji

**Plik: `middleware/validate.js`**

```javascript
// ========================================
// VALIDATION MIDDLEWARE
// ========================================

const validate = (schema) => {
  return (req, res, next) => {
    // Waliduj request body
    const { error, value } = schema.validate(req.body, {
      abortEarly: false,  // Zbierz wszystkie błędy
      stripUnknown: true  // Usuń nieznane pola
    });
    
    if (error) {
      // Sformatuj błędy
      const errors = error.details.reduce((acc, err) => {
        acc[err.path[0]] = err.message;
        return acc;
      }, {});
      
      return res.status(400).json({
        status: 'validation_error',
        errors
      });
    }
    
    // Zastąp body zwalidowanymi danymi
    req.body = value;
    next();
  };
};

module.exports = validate;
```

### Krok 4: Używanie middleware

**Plik: `routes/users.js`**

```javascript
const express = require('express');
const validate = require('../middleware/validate');
const { userRegistrationSchema, userUpdateSchema } = require('../schemas/userSchema');
const userController = require('../controllers/userController');
const { protect } = require('../middleware/auth');

const router = express.Router();

// REGISTER - z walidacją
router.post('/register',
  validate(userRegistrationSchema),
  userController.register
);

// UPDATE - z walidacją
router.put('/:id',
  protect,
  validate(userUpdateSchema),
  userController.updateUser
);

// GET (bez walidacji)
router.get('/:id', userController.getUser);

module.exports = router;
```

### Krok 5: Controller bez walidacji logiki

**Plik: `controllers/userController.js`**

```javascript
const User = require('../models/User');

// Walidacja już odbyła się w middleware!
exports.register = async (req, res, next) => {
  try {
    const { name, email, password } = req.body;
    
    // Sprawdź czy email istnieje
    const existingUser = await User.findOne({ email });
    if (existingUser) {
      return res.status(409).json({
        status: 'error',
        message: 'Email already registered'
      });
    }
    
    // Stwórz usera (password będzie zhashowany w pre-save hook)
    const user = await User.create({
      name,
      email,
      password
    });
    
    res.status(201).json({
      status: 'success',
      data: {
        id: user._id,
        name: user.name,
        email: user.email
      }
    });
  } catch (err) {
    next(err);
  }
};

exports.updateUser = async (req, res, next) => {
  try {
    const user = await User.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true, runValidators: true }
    );
    
    res.json({
      status: 'success',
      data: user
    });
  } catch (err) {
    next(err);
  }
};
```

### Krok 6: Zaawansowana walidacja

**Plik: `schemas/productSchema.js`**

```javascript
const Joi = require('joi');

const productSchema = Joi.object({
  name: Joi.string()
    .required()
    .trim(),
  
  price: Joi.number()
    .positive()
    .required(),
  
  salePrice: Joi.number()
    .positive()
    .less(Joi.ref('price'))  // Sale price < regular price
    .messages({
      'number.less': 'Sale price must be less than regular price'
    }),
  
  discount: Joi.number()
    .min(0)
    .max(100),
  
  stock: Joi.number()
    .integer()
    .min(0)
    .required(),
  
  description: Joi.string()
    .min(10)
    .max(1000),
  
  sku: Joi.string()
    .alphanum()
    .length(10)
    .required()
    .external(async (value) => {
      // Asynchroniczna walidacja - sprawdź DB
      const existingSku = await Product.findOne({ sku: value });
      if (existingSku) {
        throw new Error('SKU already exists');
      }
    }),
  
  categories: Joi.array()
    .items(Joi.string())
    .min(1)
    .required(),
  
  tags: Joi.array()
    .items(Joi.string().max(20))
    .max(10),
  
  rating: Joi.number()
    .min(0)
    .max(5)
    .precision(1)  // 1 decimal place
});

module.exports = productSchema;
```

### Krok 7: Conditional validation

**Plik: `schemas/orderSchema.js`**

```javascript
const Joi = require('joi');

const orderSchema = Joi.object({
  items: Joi.array()
    .items(Joi.object({
      productId: Joi.string().required(),
      quantity: Joi.number().integer().min(1).required()
    }))
    .min(1)
    .required(),
  
  shippingMethod: Joi.string()
    .valid('standard', 'express', 'overnight')
    .required(),
  
  // Jeśli express/overnight, wymagaj data dostawy
  deliveryDate: Joi.when('shippingMethod', {
    is: Joi.string().valid('express', 'overnight'),
    then: Joi.date().required(),
    otherwise: Joi.date().optional()
  }),
  
  // Jeśli paymentMethod = 'card', wymagaj szczegóły karty
  paymentMethod: Joi.string()
    .valid('card', 'paypal', 'bank_transfer')
    .required(),
  
  cardDetails: Joi.when('paymentMethod', {
    is: 'card',
    then: Joi.object({
      cardNumber: Joi.string().creditCard().required(),
      expiryMonth: Joi.number().min(1).max(12).required(),
      expiryYear: Joi.number().min(new Date().getFullYear()).required(),
      cvv: Joi.string().length(3).pattern(/^\d+$/).required()
    }).required(),
    otherwise: Joi.forbidden()
  })
});

module.exports = orderSchema;
```

### Krok 8: Custom validation rules

```javascript
const customizedJoi = Joi.defaults((schema) => {
  return schema.messages({
    'any.required': '{{#label}} is required',
    'string.empty': '{{#label}} cannot be empty',
    'string.email': '{{#label}} must be valid email'
  });
});

const schema = customizedJoi.object({
  email: customizedJoi.string().email().required(),
  name: customizedJoi.string().required()
});
```

### Krok 9: Testowanie walidacji w Postmanie

**POST /api/users/register**

```json
{
  "name": "John",
  "email": "john@example.com",
  "password": "Pass123",
  "passwordConfirm": "Pass123",
  "age": 30
}
```

**Jeśli brakuje wymaganych pól:**

```json
{
  "status": "validation_error",
  "errors": {
    "name": "Name is required",
    "email": "Email is required"
  }
}
```

### Krok 10: Joi vs Yup

```javascript
// JOI (bardziej zaawansowany)
const joiSchema = Joi.object({
  email: Joi.string().email().required()
});

// YUP (bardziej prosty, popularniejszy w React)
const yupSchema = Yup.object({
  email: Yup.string().email().required()
});

// Oba robią to samo, to kwestia preferencji
```

## 6. KOD DO SKOPIOWANIA

### Kompletna walidacja

```javascript
const Joi = require('joi');

const schema = Joi.object({
  email: Joi.string().email().required(),
  password: Joi.string().min(6).required(),
  age: Joi.number().min(0).max(150)
});

const validate = (schema) => (req, res, next) => {
  const { error, value } = schema.validate(req.body, {
    abortEarly: false
  });
  
  if (error) {
    const errors = error.details.reduce((acc, err) => {
      acc[err.path[0]] = err.message;
      return acc;
    }, {});
    return res.status(400).json({ errors });
  }
  
  req.body = value;
  next();
};

module.exports = validate;
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Basic Validation

1. Stwórz schema dla User
2. Implementuj middleware
3. Test w Postmanie

### Ćwiczenie 2: Advanced Rules

1. Conditional validation
2. External validation
3. Custom messages

### Ćwiczenie 3: Multiple Schemas

1. Create schema
2. Update schema
3. Query schema

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie trim()

```javascript
// ❌ BŁĄD - "  John  " przejdzie
email: Joi.string().email()

// ✅ DOBRZE
email: Joi.string().email().trim()
```

### Błąd 2: abortEarly true

```javascript
// ❌ BŁĄD - zwraca tylko pierwszy błąd
schema.validate(data, { abortEarly: true })

// ✅ DOBRZE - wszystkie błędy
schema.validate(data, { abortEarly: false })
```

### Błąd 3: stripUnknown nie ustawiony

```javascript
// ❌ BŁĄD - niespodziewane pola zostaną
schema.validate({ name: 'John', secret: 'xxx' })

// ✅ DOBRZE
schema.validate(data, { stripUnknown: true })
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Joi schematy  
✅ Middleware walidacji  
✅ Custom error messages  
✅ Zaawansowane rules  
✅ Conditional validation  

## 10. NASTĘPNA LEKCJA

**Lekcja 13.2: Pagination, Filtering, Sorting**
- Query parameters
- Database queries
- Performance

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4