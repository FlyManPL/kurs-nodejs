# TYDZIEŃ 3 - DZIEŃ 7: Sesja Praktyczna - Async Mastery

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Konwertować callback kod na Promisy
- Budować skomplikowane łańcuchy asynchroniczne
- Obsługiwać błędy w Promise
- Pracować z rzeczywistymi operacjami na plikach
- Kombinować różne techniki asynchroniczne

## 2. CZAS POTRZEBNY

**60 minut** (50 min kodowanie + 10 min testowanie)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z lekcji 3.1-3.3 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Promisify Pattern

Zamiana callback'ów na Promisy:

```javascript
// Callback style
fs.readFile('file.txt', (err, data) => {
  if (err) console.error(err);
  else console.log(data);
});

// Promise style
readFileAsync('file.txt')
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

### 4.2 Sekwencyjna vs Równoległa Obsługa

**Sekwencyjna** (jedna po drugiej):
```
Plik 1 → Plik 2 → Plik 3
[1s]   [1s]   [1s] = 3 sekundy
```

**Równoległa** (wszystkie razem):
```
Plik 1, Plik 2, Plik 3 (równocześnie)
[1s] = 1 sekunda
```

## 5. KROK PO KROKU

### Projekt: File Operations Master

**Cel:** Pełny system operacji na plikach z Promise'ami

### Krok 1: Struktura

```bash
mkdir async-mastery
cd async-mastery
mkdir data output
```

### Krok 2: Przygotuj dane testowe

```bash
# Utwórz pliki testowe
echo "Zawartość pliku 1" > data/file1.txt
echo "Zawartość pliku 2" > data/file2.txt
echo "Zawartość pliku 3" > data/file3.txt
echo "Dane: 1,2,3,4,5" > data/data.csv
```

### Krok 3: Helper Functions - Promisify FS

**Plik:** `lib/fileHelper.js`

```javascript
const fs = require('fs');
const path = require('path');

class FileHelper {
  static readAsync(filepath, encoding = 'utf8') {
    return new Promise((resolve, reject) => {
      fs.readFile(filepath, encoding, (err, data) => {
        if (err) reject(err);
        else resolve(data);
      });
    });
  }

  static writeAsync(filepath, content) {
    return new Promise((resolve, reject) => {
      fs.writeFile(filepath, content, 'utf8', (err) => {
        if (err) reject(err);
        else resolve(filepath);
      });
    });
  }

  static appendAsync(filepath, content) {
    return new Promise((resolve, reject) => {
      fs.appendFile(filepath, content, 'utf8', (err) => {
        if (err) reject(err);
        else resolve(filepath);
      });
    });
  }

  static deleteAsync(filepath) {
    return new Promise((resolve, reject) => {
      fs.unlink(filepath, (err) => {
        if (err) reject(err);
        else resolve(filepath);
      });
    });
  }

  static ensureDirAsync(dirpath) {
    return new Promise((resolve, reject) => {
      fs.mkdir(dirpath, { recursive: true }, (err) => {
        if (err) reject(err);
        else resolve(dirpath);
      });
    });
  }
}

module.exports = FileHelper;
```

### Krok 4: Logger Helper

**Plik:** `lib/logger.js`

```javascript
class Logger {
  static log(title, message) {
    console.log(`\n📝 ${title}`);
    console.log('─'.repeat(50));
    console.log(message);
  }

  static success(message) {
    console.log(`✅ ${message}`);
  }

  static error(message) {
    console.error(`❌ ${message}`);
  }

  static info(message) {
    console.log(`ℹ️  ${message}`);
  }

  static section(title) {
    console.log(`\n╔══════════════════════════════════════════════════╗`);
    console.log(`║ ${title.padEnd(48)} ║`);
    console.log(`╚══════════════════════════════════════════════════╝\n`);
  }
}

module.exports = Logger;
```

### Krok 5: Główna Aplikacja - Scenariusze

**Plik:** `app.js`

```javascript
const FileHelper = require('./lib/fileHelper');
const Logger = require('./lib/logger');

// ============================================================================
// SCENARIO 1: SEKWENCYJNA OBSŁUGA
// ============================================================================

async function scenario1_Sequential() {
  Logger.section('SCENARIO 1: Sekwencyjna obsługa');
  
  try {
    console.time('Sekwencyjna');

    const data1 = await FileHelper.readAsync('data/file1.txt');
    Logger.success('Przeczytano plik 1');

    const data2 = await FileHelper.readAsync('data/file2.txt');
    Logger.success('Przeczytano plik 2');

    const data3 = await FileHelper.readAsync('data/file3.txt');
    Logger.success('Przeczytano plik 3');

    Logger.log('Wszystkie dane:', `${data1}\n${data2}\n${data3}`);

    console.timeEnd('Sekwencyjna');
  } catch (err) {
    Logger.error(`Błąd: ${err.message}`);
  }
}

// ============================================================================
// SCENARIO 2: RÓWNOLEGŁA OBSŁUGA
// ============================================================================

async function scenario2_Parallel() {
  Logger.section('SCENARIO 2: Równoległa obsługa (Promise.all)');
  
  try {
    console.time('Równoległa');

    const results = await Promise.all([
      FileHelper.readAsync('data/file1.txt'),
      FileHelper.readAsync('data/file2.txt'),
      FileHelper.readAsync('data/file3.txt')
    ]);

    Logger.log('Wyniki:', results.map((d, i) => `Plik ${i + 1}: ${d}`).join('\n'));

    console.timeEnd('Równoległa');
  } catch (err) {
    Logger.error(`Błąd: ${err.message}`);
  }
}

// ============================================================================
// SCENARIO 3: TRANSFORMACJA
// ============================================================================

async function scenario3_Transform() {
  Logger.section('SCENARIO 3: Transformacja danych');
  
  try {
    Logger.info('Czytam plik...');
    const original = await FileHelper.readAsync('data/file1.txt');

    Logger.info('Zmieniam na wielkie litery...');
    const uppercase = original.toUpperCase();

    Logger.info('Zapisuję wynik...');
    await FileHelper.ensureDirAsync('output');
    await FileHelper.writeAsync('output/transformed.txt', uppercase);

    Logger.success('Plik transformowany zapisany!');
    Logger.log('Wynik:', uppercase);
  } catch (err) {
    Logger.error(`Błąd: ${err.message}`);
  }
}

// ============================================================================
// SCENARIO 4: ŁAŃCUCHOWANIE
// ============================================================================

async function scenario4_Chain() {
  Logger.section('SCENARIO 4: Łańcuchowanie operacji');
  
  try {
    const data = await FileHelper.readAsync('data/file1.txt');
    Logger.info('Przeczytano plik');

    const lines = data.split('\n').filter(l => l.trim()).length;
    Logger.log('Statystyka', `Liczba linii: ${lines}`);

    Logger.success('Operacja zakończona');
  } catch (err) {
    Logger.error(`Błąd: ${err.message}`);
  }
}

// ============================================================================
// SCENARIO 5: KOMBINACJA - ZAAWANSOWANA OPERACJA
// ============================================================================

async function scenario5_Combined() {
  Logger.section('SCENARIO 5: Kombinacja - Zaawansowana operacja');
  
  try {
    console.time('Kombinacja');

    Logger.info('1. Odczytuję 3 pliki równolegle...');
    const [file1, file2, file3] = await Promise.all([
      FileHelper.readAsync('data/file1.txt'),
      FileHelper.readAsync('data/file2.txt'),
      FileHelper.readAsync('data/file3.txt')
    ]);

    Logger.info('2. Przetwarzam pliki...');
    const processed1 = `[1] ${file1}`;
    const processed2 = `[2] ${file2}`;
    const processed3 = `[3] ${file3}`;

    Logger.info('3. Łączę pliki...');
    const combined = `${processed1}\n${processed2}\n${processed3}`;

    Logger.info('4. Zapisuję wynik...');
    await FileHelper.ensureDirAsync('output');
    await FileHelper.writeAsync('output/combined.txt', combined);

    Logger.success('Kombinacja zakończona!');
    Logger.log('Zawartość combined.txt:', combined);

    console.timeEnd('Kombinacja');
  } catch (err) {
    Logger.error(`Błąd: ${err.message}`);
  }
}

// ============================================================================
// MAIN
// ============================================================================

async function main() {
  console.clear();
  Logger.section('🚀 ASYNC MASTERY - Sesja Praktyczna');

  await scenario1_Sequential();
  await scenario2_Parallel();
  await scenario3_Transform();
  await scenario4_Chain();
  await scenario5_Combined();

  Logger.section('✅ Wszystkie scenariusze zakończone!');
}

main().catch(err => {
  Logger.error(`Błąd główny: ${err.message}`);
  process.exit(1);
});
```

### Krok 6: Uruchomienie

```bash
# Stwórz strukturę
mkdir lib output

# Uruchom
node app.js
```

## 6. KOD DO SKOPIOWANIA

Wszystkie kody znajdują się wyżej (3 pliki).

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Promise.allSettled()

Użyj `Promise.allSettled()` zamiast `Promise.all()`:

```javascript
Promise.allSettled([p1, p2, p3])
  .then(results => {
    results.forEach(r => {
      if (r.status === 'fulfilled') {
        console.log('✅', r.value);
      } else {
        console.log('❌', r.reason);
      }
    });
  });
```

### Ćwiczenie 2: Timeout Helper

Dodaj timeout do readAsync:

```javascript
static readAsyncWithTimeout(filepath, timeout = 5000) {
  return Promise.race([
    this.readAsync(filepath),
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error('Timeout')), timeout)
    )
  ]);
}
```

### Ćwiczenie 3: Batch Processing

Przetwarzaj wiele plików w batchach:

```javascript
static async processBatch(files, batchSize = 2) {
  for (let i = 0; i < files.length; i += batchSize) {
    const batch = files.slice(i, i + batchSize);
    await Promise.all(batch.map(f => this.readAsync(f)));
  }
}
```

## 8. CZĘSTE BŁĘDY

### Błąd 1: Await bez async

```javascript
// ❌ BŁĄD
const data = await FileHelper.readAsync('file.txt');

// ✅ DOBRZE
async function read() {
  const data = await FileHelper.readAsync('file.txt');
}
```

### Błąd 2: Promise.all vs forEach

```javascript
// ❌ WOLNO - sekwencyjna pętla
files.forEach(async f => {
  await readAsync(f);  // Czeka jeden po drugim
});

// ✅ SZYBKO - równoległa
await Promise.all(
  files.map(f => readAsync(f))  // Wszystkie razem
);
```

### Błąd 3: Brak error handling

```javascript
// ❌ BŁĄD - co jeśli się zawali?
const data = await readAsync('file.txt');

// ✅ DOBRZE
try {
  const data = await readAsync('file.txt');
} catch (err) {
  console.error('Błąd:', err);
}
```

## 9. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 3:

**Lekcja 3.1:**
✅ Event Loop - fundacja asynchroniczności

**Lekcja 3.2:**
✅ Callbacki - stary sposób
✅ Callback Hell - problem
✅ Named Functions - rozwiązanie

**Lekcja 3.3:**
✅ Promisy - nowy sposób
✅ .then(), .catch(), .finally()
✅ Łańcuchowanie
✅ Promise.all() i Promise.race()

**Lekcja 3.4 (dzisiaj):**
✅ Promisify - zamiana callback → Promise
✅ Sekwencyjna vs równoległa obsługa
✅ Transformacja danych
✅ Łańcuchowanie operacji
✅ Praktyczne scenariusze

## 10. NASTĘPNA LEKCJA

**TYDZIEŃ 4: Async/Await**

Lekcja 4.1: Async/Await Basics
- async function
- await operator
- Try/catch w async
- Porównanie z Promises

---

**Godzina**: 60 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 3 - ASYNCHRONICZNOŚĆ KOMPLETNA!