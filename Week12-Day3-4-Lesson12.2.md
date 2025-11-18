# TYDZIEŃ 12 - DZIEŃ 3-4: Unit Testing (Mocha + Chai)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Tworzyć unit testy
- Używać Mocha test framework
- Używać Chai assertions
- Testować funkcje i modele
- Uruchamiać i debugować testy

## 2. CZAS POTRZEBNY

**55 minut** (10 min teoria + 45 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Mocha (npm install mocha --save-dev) ✅
- Chai (npm install chai --save-dev) ✅
- VSCode ✅
- MongoDB (lokalna lub Atlas) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Test Structure

```javascript
// describe() - grupuje testy
describe('User Model', () => {
  // it() - pojedynczy test
  it('should create user', () => {
    // Assertion
  });
});

// Zmienna: describe (suite) → it (test)
```

### 4.2 Assertion Types

```javascript
const expect = require('chai').expect;

// ========================================
// EQUALITY
// ========================================
expect(5).to.equal(5);           // ===
expect(5).to.not.equal(6);
expect({a:1}).to.deep.equal({a:1});  // Deep

// ========================================
// TRUTHINESS
// ========================================
expect(true).to.be.true;
expect(false).to.be.false;
expect(null).to.be.null;
expect(undefined).to.be.undefined;

// ========================================
// TYPES
// ========================================
expect('hello').to.be.a('string');
expect([1,2]).to.be.an('array');
expect({}).to.be.an('object');

// ========================================
// CONDITIONS
// ========================================
expect(5).to.be.greaterThan(3);
expect(5).to.be.lessThan(10);
expect([1,2,3]).to.have.lengthOf(3);
expect({a:1}).to.have.property('a');

// ========================================
// ERRORS
// ========================================
expect(() => { throw new Error('fail'); }).to.throw();
expect(() => { throw new Error('fail'); }).to.throw(Error);
```

### 4.3 Test Lifecycle

```javascript
describe('User', () => {
  // Uruchom raz na początku
  before(function() {
    console.log('Before all tests');
  });

  // Uruchom przed każdym testem
  beforeEach(function() {
    console.log('Before each test');
  });

  it('test 1', () => {});
  it('test 2', () => {});

  // Uruchom po każdym tescie
  afterEach(function() {
    console.log('After each test');
  });

  // Uruchom raz na koniec
  after(function() {
    console.log('After all tests');
  });
});
```

## 5. KROK PO KROKU

### Krok 1: Setup

```bash
npm install mocha chai --save-dev
npm install mongoose dotenv
```

### Krok 2: Package.json Script

**Plik: `package.json`**

```json
{
  "scripts": {
    "test": "mocha",
    "test:watch": "mocha --watch",
    "test:coverage": "nyc mocha"
  }
}
```

### Krok 3: Mocha Config

**Plik: `.mocharc.json`**

```json
{
  "require": ["dotenv/config"],
  "timeout": 10000,
  "exit": true,
  "recursive": true
}
```

### Krok 4: Test Directory Structure

```
project/
├── src/
│   ├── models/
│   │   └── User.js
│   └── utils/
│       └── math.js
├── test/
│   ├── unit/
│   │   ├── models/
│   │   │   └── user.test.js
│   │   └── utils/
│   │       └── math.test.js
│   └── integration/
│       └── api.test.js
└── .mocharc.json
```

### Krok 5: Simple Unit Test

**Plik: `src/utils/math.js`**

```javascript
function add(a, b) {
  return a + b;
}

function multiply(a, b) {
  return a * b;
}

function divide(a, b) {
  if (b === 0) throw new Error('Cannot divide by zero');
  return a / b;
}

module.exports = { add, multiply, divide };
```

**Plik: `test/unit/utils/math.test.js`**

```javascript
const { expect } = require('chai');
const { add, multiply, divide } = require('../../../src/utils/math');

describe('Math Utils', () => {
  describe('add()', () => {
    it('should add two numbers', () => {
      const result = add(2, 3);
      expect(result).to.equal(5);
    });

    it('should handle negative numbers', () => {
      const result = add(-5, 3);
      expect(result).to.equal(-2);
    });

    it('should handle decimals', () => {
      const result = add(2.5, 3.5);
      expect(result).to.equal(6);
    });
  });

  describe('multiply()', () => {
    it('should multiply two numbers', () => {
      expect(multiply(3, 4)).to.equal(12);
    });

    it('should return zero', () => {
      expect(multiply(0, 100)).to.equal(0);
    });
  });

  describe('divide()', () => {
    it('should divide two numbers', () => {
      expect(divide(10, 2)).to.equal(5);
    });

    it('should throw error on divide by zero', () => {
      expect(() => divide(10, 0)).to.throw('Cannot divide by zero');
    });
  });
});
```

**Uruchamianie:**

```bash
npm test

# Output:
#   Math Utils
#     add()
#       ✓ should add two numbers
#       ✓ should handle negative numbers
#       ✓ should handle decimals
#     multiply()
#       ✓ should multiply two numbers
#       ✓ should return zero
#     divide()
#       ✓ should divide two numbers
#       ✓ should throw error on divide by zero
#
#   7 passing (5ms)
```

### Krok 6: Model Tests

**Plik: `src/models/User.js`**

```javascript
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, unique: true, required: true },
  age: { type: Number, min: 0, max: 150 }
});

module.exports = mongoose.model('User', userSchema);
```

**Plik: `test/unit/models/user.test.js`**

```javascript
const { expect } = require('chai');
const mongoose = require('mongoose');
const User = require('../../../src/models/User');

describe('User Model', () => {
  // Connect before all tests
  before(async function() {
    await mongoose.connect(process.env.MONGODB_TEST_URI);
  });

  // Clear after each test
  afterEach(async function() {
    await User.deleteMany({});
  });

  // Disconnect after all tests
  after(async function() {
    await mongoose.disconnect();
  });

  describe('Create User', () => {
    it('should create user with valid data', async () => {
      const user = await User.create({
        name: 'John',
        email: 'john@example.com',
        age: 30
      });

      expect(user).to.have.property('_id');
      expect(user.name).to.equal('John');
      expect(user.email).to.equal('john@example.com');
    });

    it('should require name', async () => {
      try {
        await User.create({
          email: 'john@example.com'
        });
        expect.fail('Should have thrown validation error');
      } catch (err) {
        expect(err.message).to.include('name');
      }
    });

    it('should enforce unique email', async () => {
      await User.create({
        name: 'John',
        email: 'john@example.com'
      });

      try {
        await User.create({
          name: 'Jane',
          email: 'john@example.com'  // Duplicate
        });
        expect.fail('Should have thrown duplicate error');
      } catch (err) {
        expect(err.code).to.equal(11000);  // Mongo duplicate key
      }
    });

    it('should validate age range', async () => {
      try {
        await User.create({
          name: 'John',
          email: 'john@example.com',
          age: -5
        });
        expect.fail('Should have thrown validation error');
      } catch (err) {
        expect(err.message).to.include('age');
      }
    });
  });

  describe('Find User', () => {
    beforeEach(async function() {
      await User.create({
        name: 'John',
        email: 'john@example.com',
        age: 30
      });
    });

    it('should find user by id', async () => {
      const user = await User.findOne({ email: 'john@example.com' });
      const found = await User.findById(user._id);
      
      expect(found).to.exist;
      expect(found.email).to.equal('john@example.com');
    });

    it('should find user by email', async () => {
      const user = await User.findOne({ email: 'john@example.com' });
      
      expect(user).to.exist;
      expect(user.name).to.equal('John');
    });

    it('should return null if not found', async () => {
      const user = await User.findOne({ email: 'notexist@example.com' });
      
      expect(user).to.be.null;
    });
  });

  describe('Update User', () => {
    beforeEach(async function() {
      await User.create({
        name: 'John',
        email: 'john@example.com',
        age: 30
      });
    });

    it('should update user', async () => {
      const user = await User.findOne({ email: 'john@example.com' });
      const updated = await User.findByIdAndUpdate(
        user._id,
        { age: 31 },
        { new: true }
      );

      expect(updated.age).to.equal(31);
    });
  });

  describe('Delete User', () => {
    beforeEach(async function() {
      await User.create({
        name: 'John',
        email: 'john@example.com'
      });
    });

    it('should delete user', async () => {
      const user = await User.findOne({ email: 'john@example.com' });
      await User.findByIdAndDelete(user._id);

      const deleted = await User.findById(user._id);
      expect(deleted).to.be.null;
    });
  });
});
```

### Krok 7: Integration Tests

**Plik: `test/integration/api.test.js`**

```javascript
const { expect } = require('chai');
const mongoose = require('mongoose');
const app = require('../../src/app');
const User = require('../../src/models/User');

// Będziemy testować z Supertest w lekcji 12.4

describe('User API', () => {
  before(async function() {
    await mongoose.connect(process.env.MONGODB_TEST_URI);
  });

  afterEach(async function() {
    await User.deleteMany({});
  });

  after(async function() {
    await mongoose.disconnect();
  });

  it('should create user via API', async () => {
    const user = await User.create({
      name: 'Test',
      email: 'test@example.com'
    });

    expect(user).to.exist;
    expect(user.email).to.equal('test@example.com');
  });
});
```

### Krok 8: Skip i Only

```javascript
describe('User', () => {
  // Pomiń ten test
  it.skip('should do something', () => {
    expect(true).to.be.true;
  });

  // Uruchom TYLKO ten test
  it.only('should do important thing', () => {
    expect(true).to.be.true;
  });

  it('other test', () => {
    // Ten NIE będzie uruchomiony gdy jest .only gdzieindziej
  });
});
```

### Krok 9: Test Helpers

**Plik: `test/helpers/setup.js`**

```javascript
const mongoose = require('mongoose');
require('dotenv').config();

// Setup test database
before(async function() {
  await mongoose.connect(process.env.MONGODB_TEST_URI);
});

// Cleanup
after(async function() {
  await mongoose.disconnect();
});

// Helper: Create test user
async function createTestUser(data = {}) {
  const User = require('../../src/models/User');
  return await User.create({
    name: 'Test User',
    email: 'test@example.com',
    ...data
  });
}

module.exports = { createTestUser };
```

**Plik: `.mocharc.json`** - Update:

```json
{
  "require": ["test/helpers/setup.js"],
  "timeout": 10000
}
```

### Krok 10: NPM Scripts

**Plik: `package.json`**

```json
{
  "scripts": {
    "test": "mocha 'test/**/*.test.js'",
    "test:watch": "mocha --watch --grep '@unit'",
    "test:unit": "mocha 'test/unit/**/*.test.js'",
    "test:integration": "mocha 'test/integration/**/*.test.js'",
    "test:coverage": "nyc mocha"
  }
}
```

## 6. KOD DO SKOPIOWANIA

### Kompletny unit test

```javascript
const { expect } = require('chai');

describe('Calculator', () => {
  it('should add numbers', () => {
    expect(2 + 2).to.equal(4);
  });

  it('should not equal wrong result', () => {
    expect(2 + 2).to.not.equal(5);
  });
});
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Math Utils Test

1. Stwórz math.js z 3+ funkcjami
2. Napisz testy dla każdej
3. Zapewni 100% coverage

### Ćwiczenie 2: Model Test

1. Stwórz Product model
2. Napisz testy CRUD
3. Test walidacji

### Ćwiczenie 3: Test Suite

1. Stwórz describe/it structure
2. Napisz 10+ testów
3. Uruchom z npm test

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie async/await

```javascript
// ❌ BŁĄD - test skończy się zanim DB odpowie
it('should create user', () => {
  User.create({ name: 'John' });
  expect(true).to.be.true;
});

// ✅ DOBRZE
it('should create user', async () => {
  await User.create({ name: 'John' });
  expect(true).to.be.true;
});
```

### Błąd 2: Brakuje done() lub return

```javascript
// ❌ BŁĄD - test może nie czekać
it('should do async', (done) => {
  setTimeout(() => {
    expect(true).to.be.true;
    // Zapomnienie done()!
  }, 100);
});

// ✅ DOBRZE
it('should do async', (done) => {
  setTimeout(() => {
    expect(true).to.be.true;
    done();
  }, 100);
});
```

### Błąd 3: Database nie connected

```javascript
// ❌ BŁĄD - brak before hook
it('should find user', async () => {
  const user = await User.findOne({});
});

// ✅ DOBRZE
before(async () => {
  await mongoose.connect(process.env.DB_URI);
});
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Unit testing (Mocha + Chai)  
✅ Assertions  
✅ Test lifecycle  
✅ Model testing  
✅ Test helpers  

## 10. NASTĘPNA LEKCJA

**Lekcja 12.3: Error Handling & Logging**
- Error types
- Error handlers
- Winston logging

---

**Godzina**: 55 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6