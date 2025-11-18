# TYDZIEŃ 13 - DZIEŃ 3-4: Pagination, Filtering, Sorting (RESTful Best Practices)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Implementować pagination
- Filtrować dane
- Sortować wyniki
- Optymalizować queries
- Zwracać metadata

## 2. CZAS POTRZEBNY

**55 minut** (10 min teoria + 45 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Express ✅
- Mongoose ✅
- Postman ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Pagination

```
GET /api/posts?page=1&limit=10

Zwraca 10 dokumentów (0-9)
Skip: (page - 1) * limit = 0
Limit: 10

GET /api/posts?page=2&limit=10

Zwraca dokumenty 10-19
Skip: (2 - 1) * 10 = 10
Limit: 10
```

### 4.2 Filtering

```
GET /api/posts?status=published&category=tech

Filtruj gdzie status = 'published' AND category = 'tech'

GET /api/posts?minPrice=100&maxPrice=500

Range filtering
```

### 4.3 Sorting

```
GET /api/posts?sort=-createdAt

- = descending (najnowsze najpierw)
+ = ascending (najstarsze najpierw)

Domyślnie: sort=createdAt (ascending)
```

## 5. KROK PO KROKU

### Krok 1: Pagination Helper

**Plik: `utils/pagination.js`**

```javascript
/**
 * Calculate skip and limit
 * page: 1-based
 * limit: docs per page
 */
const getPaginationParams = (page = 1, limit = 10) => {
  const pageNum = Math.max(1, parseInt(page));
  const limitNum = Math.max(1, Math.min(100, parseInt(limit)));  // Max 100
  
  const skip = (pageNum - 1) * limitNum;
  
  return { skip, limit: limitNum, page: pageNum };
};

module.exports = { getPaginationParams };
```

### Krok 2: Filter Helper

**Plik: `utils/filters.js`**

```javascript
/**
 * Build MongoDB filter object from query
 */
const buildFilter = (query) => {
  const filter = {};
  
  // ========================================
  // STATUS FILTER
  // ========================================
  if (query.status) {
    filter.status = query.status;
  }
  
  // ========================================
  // CATEGORY FILTER
  // ========================================
  if (query.category) {
    filter.category = query.category;
  }
  
  // ========================================
  // PRICE RANGE
  // ========================================
  if (query.minPrice || query.maxPrice) {
    filter.price = {};
    if (query.minPrice) filter.price.$gte = Number(query.minPrice);
    if (query.maxPrice) filter.price.$lte = Number(query.maxPrice);
  }
  
  // ========================================
  // DATE RANGE
  // ========================================
  if (query.startDate || query.endDate) {
    filter.createdAt = {};
    if (query.startDate) {
      filter.createdAt.$gte = new Date(query.startDate);
    }
    if (query.endDate) {
      filter.createdAt.$lte = new Date(query.endDate);
    }
  }
  
  // ========================================
  // TEXT SEARCH
  // ========================================
  if (query.search) {
    filter.$text = { $search: query.search };
  }
  
  // ========================================
  // BOOLEAN FILTERS
  // ========================================
  if (query.published !== undefined) {
    filter.published = query.published === 'true';
  }
  
  // ========================================
  // ARRAY CONTAINS (tags)
  // ========================================
  if (query.tags) {
    const tagsArray = Array.isArray(query.tags) 
      ? query.tags 
      : query.tags.split(',');
    filter.tags = { $in: tagsArray };
  }
  
  return filter;
};

module.exports = { buildFilter };
```

### Krok 3: Sort Helper

**Plik: `utils/sorting.js`**

```javascript
/**
 * Convert sort string to MongoDB format
 * Input: "-createdAt,name"
 * Output: { createdAt: -1, name: 1 }
 */
const parseSortString = (sortString = 'createdAt') => {
  const sortObj = {};
  
  const fields = sortString.split(',').map(s => s.trim());
  
  fields.forEach(field => {
    if (field.startsWith('-')) {
      // Descending
      sortObj[field.substring(1)] = -1;
    } else if (field.startsWith('+')) {
      // Ascending
      sortObj[field.substring(1)] = 1;
    } else {
      // Default ascending
      sortObj[field] = 1;
    }
  });
  
  return sortObj;
};

// Whitelist safe sort fields
const SAFE_SORT_FIELDS = ['createdAt', 'updatedAt', 'name', 'price', 'rating'];

const validateSortFields = (sortObj) => {
  for (const field of Object.keys(sortObj)) {
    if (!SAFE_SORT_FIELDS.includes(field)) {
      throw new Error(`Cannot sort by field: ${field}`);
    }
  }
  return sortObj;
};

module.exports = {
  parseSortString,
  validateSortFields
};
```

### Krok 4: Query Builder Class

**Plik: `utils/queryBuilder.js`**

```javascript
const { getPaginationParams } = require('./pagination');
const { buildFilter } = require('./filters');
const { parseSortString, validateSortFields } = require('./sorting');

class QueryBuilder {
  constructor(query, queryParams) {
    this.query = query;
    this.queryParams = queryParams;
    this.filter = {};
    this.sort = {};
    this.skip = 0;
    this.limit = 10;
    this.page = 1;
  }
  
  // Ustaw filter
  setFilter() {
    this.filter = buildFilter(this.queryParams);
    return this;
  }
  
  // Ustaw sorting
  setSort() {
    try {
      const sortObj = parseSortString(
        this.queryParams.sort || 'createdAt'
      );
      this.sort = validateSortFields(sortObj);
    } catch (err) {
      this.sort = { createdAt: -1 };  // Default sort
    }
    return this;
  }
  
  // Ustaw pagination
  setPagination() {
    const { skip, limit, page } = getPaginationParams(
      this.queryParams.page,
      this.queryParams.limit
    );
    this.skip = skip;
    this.limit = limit;
    this.page = page;
    return this;
  }
  
  // Apply all filters to query
  apply() {
    return this.query
      .find(this.filter)
      .sort(this.sort)
      .skip(this.skip)
      .limit(this.limit);
  }
  
  // Get count for pagination metadata
  async getTotal() {
    return await this.query.model.countDocuments(this.filter);
  }
  
  // Build metadata
  buildMeta(total) {
    const totalPages = Math.ceil(total / this.limit);
    
    return {
      page: this.page,
      limit: this.limit,
      total,
      totalPages,
      hasMore: this.page < totalPages,
      hasNext: this.page < totalPages,
      hasPrev: this.page > 1
    };
  }
}

module.exports = QueryBuilder;
```

### Krok 5: Controller z Pagination

**Plik: `controllers/postController.js`**

```javascript
const Post = require('../models/Post');
const QueryBuilder = require('../utils/queryBuilder');

// ========================================
// GET ALL POSTS - z pagination i filtering
// ========================================
exports.getAllPosts = async (req, res, next) => {
  try {
    const qb = new QueryBuilder(Post.find(), req.query);
    
    qb.setFilter()
      .setSort()
      .setPagination();
    
    // Pobierz total dla metadata
    const total = await qb.getTotal();
    
    // Wykonaj query
    const posts = await qb.apply();
    
    // Buduj response z metadata
    res.json({
      status: 'success',
      meta: qb.buildMeta(total),
      data: posts
    });
  } catch (err) {
    next(err);
  }
};

// ========================================
// GET POSTS WITH SEARCH (Full-text)
// ========================================
exports.searchPosts = async (req, res, next) => {
  try {
    const { q, page = 1, limit = 10 } = req.query;
    
    if (!q) {
      return res.status(400).json({
        status: 'error',
        message: 'Search query required'
      });
    }
    
    const qb = new QueryBuilder(
      Post.find(
        { $text: { $search: q } },
        { score: { $meta: 'textScore' } }
      ),
      { page, limit, sort: { score: { $meta: 'textScore' } } }
    );
    
    qb.setPagination();
    
    const total = await qb.getTotal();
    const posts = await qb.apply()
      .sort({ score: { $meta: 'textScore' } });
    
    res.json({
      status: 'success',
      meta: qb.buildMeta(total),
      data: posts
    });
  } catch (err) {
    next(err);
  }
};
```

### Krok 6: Testowanie Query Parameters

**Примеры API calls:**

```
# Strona 1, 10 docs
GET /api/posts?page=1&limit=10

# Strona 2, 20 docs
GET /api/posts?page=2&limit=20

# Filtruj po statusie i sortuj
GET /api/posts?status=published&sort=-createdAt

# Combining all
GET /api/posts?page=1&limit=10&status=published&category=tech&sort=-createdAt

# Search
GET /api/posts/search?q=nodejs&page=1&limit=10

# Price range
GET /api/products?minPrice=100&maxPrice=500

# Date range
GET /api/posts?startDate=2024-01-01&endDate=2024-12-31

# Multiple filters
GET /api/posts?status=published&tags=nodejs,javascript&sort=name
```

### Krok 7: Response Format

```json
{
  "status": "success",
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 150,
    "totalPages": 15,
    "hasMore": true,
    "hasNext": true,
    "hasPrev": false
  },
  "data": [
    {
      "_id": "...",
      "title": "Post 1",
      "createdAt": "2024-01-01T00:00:00Z"
    },
    {
      "_id": "...",
      "title": "Post 2",
      "createdAt": "2024-01-02T00:00:00Z"
    }
  ]
}
```

### Krok 8: Performance Optimization

```javascript
// ✅ DOBRZE - select only needed fields
posts = await Post.find(filter)
  .select('title createdAt author -_id')
  .sort(sort)
  .skip(skip)
  .limit(limit);

// ✅ DOBRZE - lean() dla read-only
posts = await Post.find(filter)
  .lean()
  .sort(sort)
  .skip(skip)
  .limit(limit);

// ✅ DOBRZE - index fields you filter/sort
// models/Post.js
postSchema.index({ status: 1, createdAt: -1 });
postSchema.index({ category: 1 });
```

### Krok 9: Cursor-based Pagination

```javascript
// For large datasets, use cursor-based
exports.getCursorPosts = async (req, res, next) => {
  try {
    const { cursor, limit = 10 } = req.query;
    
    let query = {};
    if (cursor) {
      query._id = { $lt: cursor };  // Docs przed tym cursorom
    }
    
    const posts = await Post.find(query)
      .sort({ _id: -1 })
      .limit(parseInt(limit) + 1);  // +1 aby wiedzieć czy jest więcej
    
    const hasMore = posts.length > limit;
    if (hasMore) posts.pop();  // Usuń extra
    
    const nextCursor = posts.length > 0 
      ? posts[posts.length - 1]._id 
      : null;
    
    res.json({
      status: 'success',
      data: posts,
      nextCursor: hasMore ? nextCursor : null,
      hasMore
    });
  } catch (err) {
    next(err);
  }
};
```

### Krok 10: Validacja Query Parameters

```javascript
const Joi = require('joi');

const querySchema = Joi.object({
  page: Joi.number().min(1).default(1),
  limit: Joi.number().min(1).max(100).default(10),
  sort: Joi.string().default('createdAt'),
  status: Joi.string().valid('draft', 'published'),
  category: Joi.string(),
  search: Joi.string(),
  minPrice: Joi.number().min(0),
  maxPrice: Joi.number().min(0)
});

const validateQuery = (schema) => (req, res, next) => {
  const { error, value } = schema.validate(req.query);
  if (error) {
    return res.status(400).json({
      status: 'error',
      message: error.message
    });
  }
  req.query = value;
  next();
};

module.exports = validateQuery;
```

## 6. KOD DO SKOPIOWANIA

### Kompletny QueryBuilder

```javascript
class QueryBuilder {
  constructor(query, queryParams) {
    this.query = query;
    this.queryParams = queryParams;
  }
  
  apply() {
    const { page = 1, limit = 10, sort = 'createdAt' } = this.queryParams;
    const skip = (page - 1) * limit;
    
    return this.query
      .find({})
      .sort(sort)
      .skip(skip)
      .limit(parseInt(limit));
  }
}
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Basic Pagination

1. Implementuj page + limit
2. Testuj różne strony
3. Zwróć metadata

### Ćwiczenie 2: Filtering

1. Dodaj filter middleware
2. Filter po 3+ polach
3. Test kombinacje

### Ćwiczenie 3: Sorting

1. Sort ascending/descending
2. Multi-field sort
3. Test performance

## 8. CZĘSTE BŁĘDY

### Błąd 1: Brakuje walidacji limit

```javascript
// ❌ BŁĄD - user może żądać 10000 docs
limit = parseInt(req.query.limit);

// ✅ DOBRZE
limit = Math.min(parseInt(req.query.limit), 100);
```

### Błąd 2: Skip calculation

```javascript
// ❌ BŁĄD - page 1 = skip 1
skip = parseInt(page);

// ✅ DOBRZE - page 1 = skip 0
skip = (parseInt(page) - 1) * limit;
```

### Błąd 3: Brakuje indeksu

```javascript
// ❌ SŁABO - bez indeksu, wolne sorting
postSchema.find().sort({ createdAt: -1 })

// ✅ DOBRZE - z indeksem
postSchema.index({ status: 1, createdAt: -1 });
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Pagination  
✅ Filtering  
✅ Sorting  
✅ QueryBuilder pattern  
✅ Performance optimization  

## 10. NASTĘPNA LEKCJA

**Lekcja 13.3: Rate Limiting & Caching**
- Express-rate-limit
- Redis caching

---

**Godzina**: 55 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6