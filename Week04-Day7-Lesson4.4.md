# TYDZIEŃ 4 - DZIEŃ 7: Sesja Praktyczna - Async Pro

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Refaktoryzować callback-based kod do async/await
- Budować aplikację pobierającą dane z wielu źródeł
- Obsługiwać timeouty i błędy
- Optymalizować performance
- Napisać pełny zaawansowany projekt

## 2. CZAS POTRZEBNY

**60 minut** (50 min kodowanie + 10 min testowanie)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z lekcji 4.1-4.3 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Refactoring Callbacks → Async/Await

```javascript
// ❌ STARY KOD - Callback Hell
fs.readFile('data.json', (err, data) => {
  if (err) {
    fs.writeFile('error.log', err.message, () => {});
  } else {
    processData(data, (result) => {
      console.log(result);
    });
  }
});

// ✅ NOWY KOD - Async/Await
async function handleData() {
  try {
    const data = await readFileAsync('data.json');
    const result = await processDataAsync(data);
    console.log(result);
  } catch (err) {
    await writeFileAsync('error.log', err.message);
  }
}
```

### 4.2 Multi-Source Data Fetching

```
Pobieranie z:
  - API 1 (weather)
  - API 2 (news)
  - API 3 (stocks)
  
Równolegle? Sekwencyjnie? Z timeoutem?
```

## 5. KROK PO KROKU

### Projekt: Data Aggregator

**Cel:** Aplikacja która pobiera dane z wielu źródeł asynchronicznie

### Krok 1: Setup

```bash
mkdir async-aggregator
cd async-aggregator
node --version
```

### Krok 2: Logger Helper

**Plik:** `lib/logger.js`

```javascript
class Logger {
  static log(title, message) {
    console.log(`\n📝 ${title}`);
    console.log('─'.repeat(50));
    console.log(message);
  }

  static success(msg) {
    console.log(`✅ ${msg}`);
  }

  static error(msg) {
    console.error(`❌ ${msg}`);
  }

  static info(msg) {
    console.log(`ℹ️  ${msg}`);
  }

  static section(title) {
    console.log(`\n╔══════════════════════════════════════════════════╗`);
    console.log(`║ ${title.padEnd(48)} ║`);
    console.log(`╚══════════════════════════════════════════════════╝\n`);
  }

  static progress(current, total, label = '') {
    const percent = Math.round((current / total) * 100);
    console.log(`⏳ ${percent}% ${label}`);
  }
}

module.exports = Logger;
```

### Krok 3: API Helpers

**Plik:** `lib/apiClient.js`

```javascript
const Logger = require('./logger');

class APIClient {
  // Symuluj różne API z różnymi opóźnieniami
  static async fetchWeather(city) {
    Logger.info(`Pobieranie pogody dla: ${city}`);
    
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        if (Math.random() > 0.1) {  // 90% sukces
          resolve({
            city,
            temp: Math.round(Math.random() * 30),
            condition: ['Sunny', 'Rainy', 'Cloudy'][Math.floor(Math.random() * 3)]
          });
        } else {
          reject(new Error('Weather API error'));
        }
      }, 1000 + Math.random() * 500);
    });
  }

  static async fetchNews(category) {
    Logger.info(`Pobieranie wiadomości: ${category}`);
    
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        if (Math.random() > 0.15) {  // 85% sukces
          resolve({
            category,
            headlines: [
              'Breaking: Technology advances',
              'Market trends report',
              'Latest developments'
            ][Math.floor(Math.random() * 3)],
            count: Math.floor(Math.random() * 20) + 1
          });
        } else {
          reject(new Error('News API error'));
        }
      }, 800 + Math.random() * 400);
    });
  }

  static async fetchStocks(ticker) {
    Logger.info(`Pobieranie kursu: ${ticker}`);
    
    return new Promise((resolve, reject) => {
      setTimeout(() => {
        if (Math.random() > 0.2) {  // 80% sukces
          resolve({
            ticker,
            price: Math.round(Math.random() * 500 * 100) / 100,
            change: (Math.random() - 0.5) * 10
          });
        } else {
          reject(new Error('Stocks API error'));
        }
      }, 1200 + Math.random() * 600);
    });
  }

  // Fetch z timeoutem
  static async fetchWithTimeout(promise, timeoutMs = 5000) {
    return Promise.race([
      promise,
      new Promise((_, reject) =>
        setTimeout(() => reject(new Error('Timeout')), timeoutMs)
      )
    ]);
  }
}

module.exports = APIClient;
```

### Krok 4: Aggregator z różnymi strategiami

**Plik:** `lib/aggregator.js`

```javascript
const APIClient = require('./apiClient');
const Logger = require('./logger');

class Aggregator {
  // STRATEGIA 1: Sekwencyjna (czeka na każdy)
  static async sequentialFetch() {
    Logger.section('STRATEGIA 1: Sekwencyjna');
    console.time('sequential');

    try {
      Logger.info('Pobieranie weather...');
      const weather = await APIClient.fetchWeather('Warsaw');
      Logger.success(`Pogoda: ${weather.temp}°C, ${weather.condition}`);

      Logger.info('Pobieranie news...');
      const news = await APIClient.fetchNews('tech');
      Logger.success(`Wiadomości: ${news.headlines}`);

      Logger.info('Pobieranie stocks...');
      const stocks = await APIClient.fetchStocks('AAPL');
      Logger.success(`Akcje: $${stocks.price}`);

      console.timeEnd('sequential');
      return { weather, news, stocks };
    } catch (err) {
      Logger.error(`Błąd: ${err.message}`);
      throw err;
    }
  }

  // STRATEGIA 2: Równoległa (wszystkie naraz)
  static async parallelFetch() {
    Logger.section('STRATEGIA 2: Równoległa (Promise.all)');
    console.time('parallel');

    try {
      const [weather, news, stocks] = await Promise.all([
        APIClient.fetchWeather('London'),
        APIClient.fetchNews('business'),
        APIClient.fetchStocks('GOOGL')
      ]);

      Logger.success(`Pogoda: ${weather.temp}°C`);
      Logger.success(`Wiadomości: ${news.headlines}`);
      Logger.success(`Akcje: $${stocks.price}`);

      console.timeEnd('parallel');
      return { weather, news, stocks };
    } catch (err) {
      Logger.error(`BŁĄD (przerywa całość): ${err.message}`);
      throw err;
    }
  }

  // STRATEGIA 3: Tolerancyjna (allSettled)
  static async tolerantFetch() {
    Logger.section('STRATEGIA 3: Tolerancyjna (Promise.allSettled)');
    console.time('tolerant');

    const results = await Promise.allSettled([
      APIClient.fetchWeather('Paris'),
      APIClient.fetchNews('health'),
      APIClient.fetchStocks('MSFT')
    ]);

    const [weatherRes, newsRes, stocksRes] = results;

    if (weatherRes.status === 'fulfilled') {
      Logger.success(`Pogoda: ${weatherRes.value.temp}°C`);
    } else {
      Logger.error(`Pogoda: ${weatherRes.reason.message}`);
    }

    if (newsRes.status === 'fulfilled') {
      Logger.success(`Wiadomości: ${newsRes.value.headlines}`);
    } else {
      Logger.error(`Wiadomości: ${newsRes.reason.message}`);
    }

    if (stocksRes.status === 'fulfilled') {
      Logger.success(`Akcje: $${stocksRes.value.price}`);
    } else {
      Logger.error(`Akcje: ${stocksRes.reason.message}`);
    }

    console.timeEnd('tolerant');
    return results;
  }

  // STRATEGIA 4: Z Timeoutami
  static async fetchWithTimeouts() {
    Logger.section('STRATEGIA 4: Z Timeoutami (2s każdy)');
    console.time('timeouts');

    try {
      const [weather, news, stocks] = await Promise.all([
        APIClient.fetchWithTimeout(APIClient.fetchWeather('Berlin'), 2000),
        APIClient.fetchWithTimeout(APIClient.fetchNews('science'), 2000),
        APIClient.fetchWithTimeout(APIClient.fetchStocks('AMZN'), 2000)
      ]);

      Logger.success(`Pogoda: ${weather.temp}°C`);
      Logger.success(`Wiadomości: ${news.headlines}`);
      Logger.success(`Akcje: $${stocks.price}`);

      console.timeEnd('timeouts');
      return { weather, news, stocks };
    } catch (err) {
      Logger.error(`Błąd: ${err.message}`);
      throw err;
    }
  }

  // STRATEGIA 5: Retry + Fallback
  static async fetchWithRetry() {
    Logger.section('STRATEGIA 5: Retry + Fallback');

    async function fetchWithRetry(fn, maxRetries = 2) {
      for (let i = 0; i < maxRetries; i++) {
        try {
          return await fn();
        } catch (err) {
          if (i === maxRetries - 1) throw err;
          Logger.info(`Retry ${i + 1}/${maxRetries - 1}...`);
          await new Promise(r => setTimeout(r, 500));
        }
      }
    }

    try {
      console.time('retry');

      const results = await Promise.allSettled([
        fetchWithRetry(() => APIClient.fetchWeather('Tokyo'), 3),
        fetchWithRetry(() => APIClient.fetchNews('sports'), 3),
        fetchWithRetry(() => APIClient.fetchStocks('FB'), 3)
      ]);

      results.forEach((r, i) => {
        if (r.status === 'fulfilled') {
          Logger.success(`API ${i + 1}: OK`);
        } else {
          Logger.error(`API ${i + 1}: ${r.reason.message}`);
        }
      });

      console.timeEnd('retry');
      return results;
    } catch (err) {
      Logger.error(`Nie mogę: ${err.message}`);
      throw err;
    }
  }
}

module.exports = Aggregator;
```

### Krok 5: Main Application

**Plik:** `app.js`

```javascript
const Aggregator = require('./lib/aggregator');
const Logger = require('./lib/logger');

async function main() {
  console.clear();

  Logger.section('🚀 DATA AGGREGATOR - Async Pro');

  try {
    // Strategia 1
    await Aggregator.sequentialFetch();
    await new Promise(r => setTimeout(r, 1000));

    // Strategia 2
    await Aggregator.parallelFetch();
    await new Promise(r => setTimeout(r, 1000));

    // Strategia 3
    await Aggregator.tolerantFetch();
    await new Promise(r => setTimeout(r, 1000));

    // Strategia 4
    await Aggregator.fetchWithTimeouts();
    await new Promise(r => setTimeout(r, 1000));

    // Strategia 5
    await Aggregator.fetchWithRetry();

  } catch (err) {
    Logger.error(`Krytyczny błąd: ${err.message}`);
    process.exit(1);
  }

  Logger.section('✅ Wszystkie strategie testowane!');
}

main();
```

### Krok 6: Uruchomienie

```bash
# Stwórz strukturę
mkdir lib

# Umieść wszystkie pliki
# lib/logger.js, lib/apiClient.js, lib/aggregator.js, app.js

# Uruchom
node app.js
```

## 6. KOD DO SKOPIOWANIA

Wszystkie kody znajdują się wyżej (4 pliki).

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Custom Strategy

Dodaj nową strategię (np. "fetch only weather and stocks, skip news")

### Ćwiczenie 2: Caching

Dodaj cache aby nie pobierać tego samego 2x.

### Ćwiczenie 3: Progress Tracker

Śledź progress pobierania (50%, 75%, 100%)

## 8. CZĘSTE BŁĘDY

### Błąd 1: Promise.all() zamiast allSettled()

```javascript
// ❌ Jeśli jeden się zawali - wszystko pada
const results = await Promise.all([api1(), api2(), api3()]);

// ✅ Dla niezawodności
const results = await Promise.allSettled([api1(), api2(), api3()]);
```

### Błąd 2: Brak timeoutów

```javascript
// ❌ API może wisiać na zawsze
await fetchData();

// ✅ Z timeoutem
await Promise.race([
  fetchData(),
  new Promise((_, reject) =>
    setTimeout(() => reject(new Error('Timeout')), 5000)
  )
]);
```

### Błąd 3: Brak error handling

```javascript
// ❌ Aplikacja się zawali
const data = await riskyFunction();

// ✅ Obsługuj błędy
try {
  const data = await riskyFunction();
} catch (err) {
  Logger.error(err.message);
}
```

## 9. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 4:

**Lekcja 4.1:**
✅ Async/Await basics
✅ Porównanie z Promises

**Lekcja 4.2:**
✅ Try/catch w pętlach
✅ Finally - czyszczenie
✅ Timeouty
✅ Race conditions

**Lekcja 4.3:**
✅ Promise.all() vs allSettled()
✅ Retry logic
✅ Debounce i throttle

**Lekcja 4.4 (dzisiaj):**
✅ Refactoring callback → async/await
✅ Multi-source data fetching
✅ Diferentes strategie
✅ Pełny praktyczny projekt

## 10. NASTĘPNA LEKCJA

**TYDZIEŃ 5: NPM i Package.json**

Lekcja 5.1: Inicjalizacja projektu
- npm init
- package.json struktura
- Semantyczne wersjonowanie

---

**Godzina**: 60 min  
**Typ**: Projekt  
**Status**: 🎉 TYDZIEŃ 4 - ASYNC/AWAIT OPANOWANY!**

---

## 📊 POSTĘP NAUKI

```
Tydzień 1: Fundamenty ✅
Tydzień 2: Moduły ✅
Tydzień 3: Asynchroniczność (Promises) ✅
Tydzień 4: Async/Await ✅
    ↓
Tydzień 5-6: NPM
Tydzień 7-8: Express.js
Tydzień 9-10: MongoDB
...itd
```

---

**Gratulacje! Opanowałeś async/await!** 🎉