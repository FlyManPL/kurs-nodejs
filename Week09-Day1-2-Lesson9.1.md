# TYDZIEŃ 9 - DZIEŃ 1-2: MongoDB - Podstawy

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Zrozumieć koncepcję baz dokumentowych
- Pracować z MongoDB Atlas (cloud)
- Wykonywać CRUD operacje
- Rozumieć Collections i Documents
- Pracować z MongoDB GUI (Compass)

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Konto na MongoDB Atlas (darmowe) ✅
- Postman do testowania ✅
- MongoDB Compass (opcjonalnie) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Bazy Danych - Porównanie

```
RELACYJNE (SQL)          DOKUMENTOWE (NoSQL)
┌─────────────────────┬─────────────────────┐
│ Tabela              │ Collection          │
│ Wiersz              │ Document            │
│ Kolumna             │ Field               │
│ Schema              │ Schema-less         │
│ ACID                │ Eventually Consistent│
│ Normalizacja        │ Denormalizacja      │
└─────────────────────┴─────────────────────┘

SQL:      Users table  →  Rows  →  Columns
MongoDB:  users collection → documents → fields
```

### 4.2 MongoDB Structure

```javascript
// Database
// └── Collections
//     └── Documents
//         └── Fields

// users (collection)
[
  {
    _id: ObjectId("..."),      // Unique ID (auto)
    name: "John",              // Field
    email: "john@example.com",
    age: 30,
    active: true
  },
  {
    _id: ObjectId("..."),
    name: "Jane",
    email: "jane@example.com",
    age: 25,
    verified: false
  }
]
```

### 4.3 CRUD Operacje

```
CREATE - Dodaj nowy dokument
READ   - Pobierz dokumenty
UPDATE - Zmień istniejący
DELETE - Usuń dokument
```

### 4.4 MongoDB Query Language

```javascript
// CREATE
db.users.insertOne({ name: "John" })

// READ
db.users.find()                    // Wszystkie
db.users.find({ name: "John" })    // Z filtrem
db.users.findOne({ _id: "..." })   // Jeden

// UPDATE
db.users.updateOne({ _id }, { $set: { age: 31 } })

// DELETE
db.users.deleteOne({ _id })
```

## 5. KROK PO KROKU

### Krok 1: Stwórz konto MongoDB Atlas

1. Przejdź do: https://www.mongodb.com/cloud/atlas
2. Zaloguj się lub zarejestruj (darmowe)
3. Stwórz nowy projekt
4. Stwórz cluster (Cloud provider: AWS, Region: Europe)
5. Czekaj na deployment (~5 min)

### Krok 2: Utwórz bazę i usera

1. W atlasie: Database Access → Add Database User
   - Username: `admin`
   - Password: Generuj bezpieczne hasło
   - Przyznaj role: `Atlas admin`
2. Network Access → Add IP Address
   - Dodaj: `0.0.0.0/0` (wszystkie IP - dla development!)

### Krok 3: Pobierz Connection String

1. Clusters → Connect
2. Connect your application
3. Kopiuj connection string
4. Zamień `<password>` na hasło z kroku 2

```
mongodb+srv://admin:<password>@cluster.mongodb.net/?retryWrites=true&w=majority
```

### Krok 4: Setup projektu Node.js

```bash
mkdir mongodb-app
cd mongodb-app

npm init -y
npm install mongodb dotenv
npm install -D nodemon

code .
```

### Krok 5: Environment Variables

**Plik: `.env`**

```env
MONGODB_URI=mongodb+srv://admin:PASSWORD@cluster.mongodb.net/shop?retryWrites=true&w=majority
PORT=3000
```

### Krok 6: Połączenie do MongoDB

**Plik: `app.js`**

```javascript
const { MongoClient } = require('mongodb');
require('dotenv').config();

const MONGODB_URI = process.env.MONGODB_URI;

// Klient MongoDB
const client = new MongoClient(MONGODB_URI);

// Asynchroniczna funkcja do łączenia
async function connectDB() {
  try {
    await client.connect();
    console.log('✅ Connected to MongoDB');
    
    // Pobierz bazę i collection
    const database = client.db('shop');
    const products = database.collection('products');
    
    return { database, products };
  } catch (err) {
    console.error('❌ MongoDB connection error:', err);
    process.exit(1);
  }
}

// Testuj połączenie
connectDB().then(({ products }) => {
  console.log('📊 Ready to use collection: products');
  process.exit(0);
});
```

**Test:**

```bash
node app.js

# Output:
# ✅ Connected to MongoDB
# 📊 Ready to use collection: products
```

### Krok 7: CREATE - Dodaj dokumenty

**Plik: `app.js`** - Dodaj:

```javascript
async function createProducts() {
  try {
    await client.connect();
    const database = client.db('shop');
    const products = database.collection('products');

    // ========================================
    // INSERT ONE
    // ========================================
    const result1 = await products.insertOne({
      name: 'Laptop',
      price: 1200,
      stock: 5,
      category: 'Electronics',
      createdAt: new Date()
    });

    console.log(`✅ Inserted document with ID: ${result1.insertedId}`);

    // ========================================
    // INSERT MANY
    // ========================================
    const docs = [
      { name: 'Mouse', price: 25, stock: 50 },
      { name: 'Keyboard', price: 75, stock: 30 },
      { name: 'Monitor', price: 300, stock: 10 }
    ];

    const result2 = await products.insertMany(docs);
    console.log(`✅ Inserted ${result2.insertedIds.length} documents`);

    process.exit(0);
  } catch (err) {
    console.error('❌ Error:', err);
    process.exit(1);
  } finally {
    await client.close();
  }
}

createProducts();
```

**Output:**

```
✅ Inserted document with ID: ObjectId("...")
✅ Inserted 3 documents
```

### Krok 8: READ - Pobierz dokumenty

**Plik: `app.js`** - Dodaj:

```javascript
async function readProducts() {
  try {
    await client.connect();
    const database = client.db('shop');
    const products = database.collection('products');

    // ========================================
    // FIND ALL
    // ========================================
    console.log('\n📋 All products:');
    const allProducts = await products.find({}).toArray();
    console.log(allProducts);

    // ========================================
    // FIND WITH FILTER
    // ========================================
    console.log('\n🔍 Expensive products (> $100):');
    const expensive = await products
      .find({ price: { $gt: 100 } })
      .toArray();
    console.log(expensive);

    // ========================================
    // FIND ONE
    // ========================================
    console.log('\n🔍 Find by name:');
    const laptop = await products.findOne({ name: 'Laptop' });
    console.log(laptop);

    // ========================================
    // COUNT
    // ========================================
    const count = await products.countDocuments();
    console.log(`\n📊 Total products: ${count}`);

    process.exit(0);
  } catch (err) {
    console.error('❌ Error:', err);
    process.exit(1);
  } finally {
    await client.close();
  }
}

readProducts();
```

### Krok 9: UPDATE - Aktualizuj dokumenty

**Plik: `app.js`** - Dodaj:

```javascript
async function updateProducts() {
  try {
    await client.connect();
    const database = client.db('shop');
    const products = database.collection('products');

    // ========================================
    // UPDATE ONE
    // ========================================
    const result = await products.updateOne(
      { name: 'Laptop' },
      { $set: { price: 1100, stock: 3 } }
    );

    console.log(`✅ Modified ${result.modifiedCount} document(s)`);

    // ========================================
    // UPDATE MANY
    // ========================================
    const result2 = await products.updateMany(
      { price: { $lt: 50 } },
      { $set: { onSale: true } }
    );

    console.log(`✅ Updated ${result2.modifiedCount} cheap items`);

    // ========================================
    // VERIFY
    // ========================================
    const updated = await products.findOne({ name: 'Laptop' });
    console.log('\n✅ Updated Laptop:', updated);

    process.exit(0);
  } catch (err) {
    console.error('❌ Error:', err);
    process.exit(1);
  } finally {
    await client.close();
  }
}

updateProducts();
```

### Krok 10: DELETE - Usuń dokumenty

**Plik: `app.js`** - Dodaj:

```javascript
async function deleteProducts() {
  try {
    await client.connect();
    const database = client.db('shop');
    const products = database.collection('products');

    // ========================================
    // DELETE ONE
    // ========================================
    const result1 = await products.deleteOne({ name: 'Mouse' });
    console.log(`✅ Deleted ${result1.deletedCount} document(s)`);

    // ========================================
    // DELETE MANY
    // ========================================
    const result2 = await products.deleteMany({ stock: { $lt: 5 } });
    console.log(`✅ Deleted ${result2.deletedCount} low-stock items`);

    // ========================================
    // VERIFY
    // ========================================
    const count = await products.countDocuments();
    console.log(`\n📊 Remaining products: ${count}`);

    process.exit(0);
  } catch (err) {
    console.error('❌ Error:', err);
    process.exit(1);
  } finally {
    await client.close();
  }
}

deleteProducts();
```

## 6. KOD DO SKOPIOWANIA

### Kompletna CRUD aplikacja

```javascript
const { MongoClient } = require('mongodb');
require('dotenv').config();

const URI = process.env.MONGODB_URI;
const client = new MongoClient(URI);

async function main() {
  try {
    await client.connect();
    const db = client.db('shop');
    const col = db.collection('products');

    // CREATE
    await col.insertMany([
      { name: 'Laptop', price: 1200 },
      { name: 'Mouse', price: 25 }
    ]);

    // READ
    const all = await col.find().toArray();
    console.log('All:', all);

    // UPDATE
    await col.updateOne(
      { name: 'Laptop' },
      { $set: { price: 1100 } }
    );

    // DELETE
    await col.deleteOne({ name: 'Mouse' });

    process.exit(0);
  } finally {
    await client.close();
  }
}

main();
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: CRUD Operacje

1. Dodaj 5 produktów
2. Pobierz wszystkie
3. Aktualizuj cenę jednego
4. Usuń jedno

### Ćwiczenie 2: Filtry

1. Znajdź produkty > $100
2. Znajdź po kategorii
3. Posortuj po cenie

### Ćwiczenie 3: Agregacja

Policz ile produktów w każdej kategorii

## 8. CZĘSTE BŁĘDY

### Błąd 1: Connection string bez hasła

```javascript
// ❌ BŁĄD
const uri = 'mongodb+srv://admin:@cluster...';

// ✅ DOBRZE
const uri = 'mongodb+srv://admin:PASSWORD@cluster...';
```

### Błąd 2: Zapomnienie await

```javascript
// ❌ BŁĄD
const result = products.find();  // Promise!

// ✅ DOBRZE
const result = await products.find().toArray();
```

### Błąd 3: IP Address nie dodany

```
// ❌ BŁĄD - Error: not authorized on admin to execute command

// ✅ DOBRZE - Dodaj IP w Network Access
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ MongoDB Atlas setup  
✅ Connection string  
✅ Collections i Documents  
✅ CRUD operacje  
✅ Filtry i query  

## 10. NASTĘPNA LEKCJA

**Lekcja 9.2: Mongoose - Modele i Schematy**
- Schema definition
- Model creation
- Validation

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4