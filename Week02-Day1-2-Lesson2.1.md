# TYDZIEŃ 2 - DZIEŃ 1-2: Moduł FS (File System)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Czytać pliki za pomocą `fs.readFile()` i `fs.readFileSync()`
- Pisać pliki za pomocą `fs.writeFile()` i `fs.appendFile()`
- Usuwać i przenosić pliki
- Pracować z katalogami
- Obsługiwać błędy przy operacjach na plikach

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z Tygodnia 1 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Czym jest File System (FS)?

FS (File System) = moduł wbudowany w Node.js do pracy z plikami i folderami

```
Bez fs:
❌ Nie możesz czytać plików
❌ Nie możesz pisać plików
❌ Nie możesz zarządzać folderami

Z fs:
✅ Czytanie plików
✅ Pisanie plików
✅ Usuwanie, kopiowanie, przenoszenie
✅ Tworzenie katalogów
```

### 4.2 Synchroniczny vs Asynchroniczny

**Synchroniczny** (blokujący):
```
1. Rozpocznij czytanie pliku
2. CZEKAJ (program zamrznięty!)
3. Plik przeczytany
4. Idź do następnej linii
```

**Asynchroniczny** (nieblokujący):
```
1. Rozpocznij czytanie pliku
2. Idzcie do następnej linii (nie czekaj!)
3. Kiedy plik gotowy → callback
4. Obsłuż wynik
```

**Kiedy używać:**
- **Sync**: Skrypty małe, startup aplikacji
- **Async**: Produkcja, duże pliki, wielokrotne operacje

### 4.3 Struktura fs.readFile()

```javascript
fs.readFile('plik.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Błąd:', err);
  } else {
    console.log('Zawartość:', data);
  }
});
```

**Parametry:**
1. **'plik.txt'** - ścieżka do pliku
2. **'utf8'** - encoding (format tekstu)
3. **(err, data) => {}** - callback funkcja

**Callback parametry:**
- **err** - błąd (null jeśli OK)
- **data** - zawartość pliku

### 4.4 Kodowania (encodings)

| Encoding | Użycie | Przykład |
|----------|--------|---------|
| utf8 | Zwykły tekst | Polskie znaki OK ✅ |
| ascii | Tylko ASCII | Polski tekst zły ❌ |
| base64 | Binarne | Obrazy, pliki binarne |
| hex | Heksadecymalne | Debugowanie |

### 4.5 Błędy przy operacjach FS

```
ENOENT - plik nie istnieje
EACCES - brak dostępu
EISDIR - to jest katalog, nie plik
ENOTDIR - to nie jest katalog
```

## 5. KROK PO KROKU

### Projekt: Logger aplikacji

**Cel:** Aplikacja, która zapisuje logi do pliku

### Krok 1: Utwórz strukturę

```bash
mkdir fs-project
cd fs-project
mkdir logs data
```

### Krok 2: Czytanie pliku (synchronicznie)

**Plik:** `1-read-sync.js`

```javascript
const fs = require('fs');

console.log('=== CZYTANIE PLIKU (Synchronicznie) ===\n');

try {
  // Czytaj synchronicznie
  const data = fs.readFileSync('data.txt', 'utf8');
  
  console.log('Zawartość pliku:');
  console.log(data);
  console.log('\n✅ Plik przeczytany pomyślnie!');
  
} catch (error) {
  console.error('❌ Błąd:', error.message);
}
```

**Tworzenie `data.txt`:**
```
Cześć! To jest zawartość pliku.
Linia 2
Linia 3
```

**Uruchomienie:**
```bash
node 1-read-sync.js
```

**Output:**
```
=== CZYTANIE PLIKU (Synchronicznie) ===

Zawartość pliku:
Cześć! To jest zawartość pliku.
Linia 2
Linia 3

✅ Plik przeczytany pomyślnie!
```

### Krok 3: Czytanie pliku (asynchronicznie)

**Plik:** `2-read-async.js`

```javascript
const fs = require('fs');

console.log('=== CZYTANIE PLIKU (Asynchronicznie) ===\n');

console.log('📂 Zaczynam czytać plik...');
console.log('⏳ Czekam...\n');

// Czytaj asynchronicznie
fs.readFile('data.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('❌ Błąd:', err.message);
    return;
  }
  
  console.log('✅ Plik przeczytany!');
  console.log('Zawartość:');
  console.log(data);
});

console.log('💡 To wyświetli się PRZED zawartością pliku!');
```

**Uruchomienie:**
```bash
node 2-read-async.js
```

**Output (zwróć uwagę na kolejność!):**
```
=== CZYTANIE PLIKU (Asynchronicznie) ===

📂 Zaczynam czytać plik...
⏳ Czekam...

💡 To wyświetli się PRZED zawartością pliku!
✅ Plik przeczytany!
Zawartość:
Cześć! To jest zawartość pliku.
Linia 2
Linia 3
```

### Krok 4: Pisanie do pliku

**Plik:** `3-write.js`

```javascript
const fs = require('fs');

console.log('=== PISANIE DO PLIKU ===\n');

// Treść do zapisania
const content = `Dziennik zdarzeń
================
${new Date().toLocaleString('pl-PL')}
Aplikacja uruchomiona
Status: OK
`;

// Zapisz do pliku
fs.writeFile('logs/event.log', content, 'utf8', (err) => {
  if (err) {
    console.error('❌ Błąd zapisu:', err.message);
    return;
  }
  console.log('✅ Zawartość zapisana do logs/event.log');
});
```

**Uruchomienie:**
```bash
node 3-write.js
```

**Sprawdzenie:**
```bash
type logs\event.log          # Windows
cat logs/event.log            # Linux/Mac
```

### Krok 5: Dopisywanie do pliku

**Plik:** `4-append.js`

```javascript
const fs = require('fs');

console.log('=== DOPISYWANIE DO PLIKU ===\n');

const newLog = `${new Date().toLocaleString('pl-PL')} - Nowe zdarzenie\n`;

// Dopisz do istniejącego pliku
fs.appendFile('logs/event.log', newLog, 'utf8', (err) => {
  if (err) {
    console.error('❌ Błąd:', err.message);
    return;
  }
  console.log('✅ Linia dodana do logu');
});
```

### Krok 6: Pracy z katalogami

**Plik:** `5-directories.js`

```javascript
const fs = require('fs');

console.log('=== PRACY Z KATALOGAMI ===\n');

// 1. Czytaj zawartość folderu
console.log('--- Zawartość folderu `data`: ---');
fs.readdir('data', (err, files) => {
  if (err) {
    console.error('❌ Błąd:', err.message);
    return;
  }
  console.log('Pliki:', files);
});

// 2. Sprawdzenie czy katalog istnieje
fs.stat('logs', (err, stats) => {
  if (err) {
    console.error('logs nie istnieje');
    return;
  }
  
  if (stats.isDirectory()) {
    console.log('\n✅ logs to katalog');
    console.log('Rozmiar:', stats.size, 'bajtów');
    console.log('Data modyfikacji:', stats.mtime);
  }
});

// 3. Utwórz nowy katalog
fs.mkdir('logs/archive', { recursive: true }, (err) => {
  if (err) {
    console.error('❌ Błąd:', err.message);
    return;
  }
  console.log('\n✅ Katalog logs/archive utworzony');
});
```

### Krok 7: Usuwanie i kopiowanie plików

**Plik:** `6-delete-copy.js`

```javascript
const fs = require('fs');
const path = require('path');

console.log('=== USUWANIE I KOPIOWANIE ===\n');

// 1. Kopiowanie pliku
fs.copyFile('logs/event.log', 'logs/event-backup.log', (err) => {
  if (err) {
    console.error('❌ Błąd kopiowania:', err.message);
    return;
  }
  console.log('✅ Plik skopiowany');
});

// 2. Usunięcie pliku (po pewnym czasie)
setTimeout(() => {
  fs.unlink('logs/event-backup.log', (err) => {
    if (err) {
      console.error('❌ Błąd usuwania:', err.message);
      return;
    }
    console.log('✅ Plik usunięty');
  });
}, 1000);

// 3. Przeniesienie/zmiana nazwy
setTimeout(() => {
  fs.rename('logs/event.log', 'logs/main-event.log', (err) => {
    if (err) {
      console.error('❌ Błąd przeniesienia:', err.message);
      return;
    }
    console.log('✅ Plik przeniesiony/przesunięty');
  });
}, 2000);
```

## 6. KOD DO SKOPIOWANIA

### Pełny Logger

**Plik:** `logger.js` (moduł)

```javascript
const fs = require('fs');
const path = require('path');

class Logger {
  constructor(logDir = 'logs') {
    this.logDir = logDir;
    
    // Utwórz katalog logów jeśli nie istnieje
    if (!fs.existsSync(logDir)) {
      fs.mkdirSync(logDir, { recursive: true });
    }
  }

  log(message, level = 'INFO') {
    const timestamp = new Date().toLocaleString('pl-PL');
    const logMessage = `[${timestamp}] ${level}: ${message}\n`;
    const logFile = path.join(this.logDir, 'app.log');

    fs.appendFile(logFile, logMessage, 'utf8', (err) => {
      if (err) console.error('Logger error:', err);
      else console.log(`✅ [${level}] ${message}`);
    });
  }

  info(message) {
    this.log(message, 'INFO');
  }

  warn(message) {
    this.log(message, 'WARN');
  }

  error(message) {
    this.log(message, 'ERROR');
  }

  success(message) {
    this.log(message, 'SUCCESS');
  }
}

module.exports = Logger;
```

**Plik:** `app.js` (użycie)

```javascript
const Logger = require('./logger');

const logger = new Logger('logs');

console.log('=== TESTOWANIE LOGGERA ===\n');

logger.info('Aplikacja uruchomiona');
logger.success('Połączenie nawiązane');
logger.warn('Niska pamięć RAM');
logger.error('Nie można otworzyć pliku');
```

**Uruchomienie:**
```bash
node app.js
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Czytaj i złącz pliki

```javascript
// Czytaj data1.txt i data2.txt
// Zapisz połączoną zawartość do output.txt

const fs = require('fs');

fs.readFile('data/data1.txt', 'utf8', (err, data1) => {
  if (err) {
    console.error(err);
    return;
  }
  
  fs.readFile('data/data2.txt', 'utf8', (err, data2) => {
    if (err) {
      console.error(err);
      return;
    }
    
    const combined = data1 + '\n' + data2;
    fs.writeFile('output.txt', combined, (err) => {
      if (err) console.error(err);
      else console.log('✅ Pliki połączone!');
    });
  });
});
```

### Ćwiczenie 2: Lista plików

```javascript
const fs = require('fs');

fs.readdir('data', (err, files) => {
  if (err) {
    console.error('Błąd:', err);
    return;
  }
  
  console.log('Pliki w katalogu data:');
  files.forEach((file, index) => {
    console.log(`${index + 1}. ${file}`);
  });
});
```

### Ćwiczenie 3: Kopia zapasowa

```javascript
const fs = require('fs');
const path = require('path');

const sourceFile = 'important.txt';
const backupFile = `backup-${Date.now()}.txt`;

fs.copyFile(sourceFile, backupFile, (err) => {
  if (err) {
    console.error('❌ Błąd kopii:', err);
  } else {
    console.log(`✅ Kopia zapasowa: ${backupFile}`);
  }
});
```

## 8. CZĘSTE BŁĘDY

### Błąd 1: "ENOENT: no such file"

```javascript
// ❌ BŁĄD
fs.readFile('plik.txt', 'utf8', (err, data) => {
  console.log(data);  // plik nie istnieje!
});

// ✅ DOBRZE
fs.readFile('plik.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Plik nie znaleziony');
    return;
  }
  console.log(data);
});
```

### Błąd 2: "Brak callback w writeFile"

```javascript
// ❌ BŁĄD
fs.writeFile('plik.txt', 'tekst');

// ✅ DOBRZE
fs.writeFile('plik.txt', 'tekst', (err) => {
  if (err) console.error(err);
});
```

### Błąd 3: "Callback Hell"

```javascript
// ❌ ZŁOŚLIWY KOD
fs.readFile('1.txt', (err, d1) => {
  fs.readFile('2.txt', (err, d2) => {
    fs.readFile('3.txt', (err, d3) => {
      fs.writeFile('out.txt', d1+d2+d3, (err) => {
        // Zaokopany w zagnieżdżeniu!
      });
    });
  });
});

// ✅ LEPSZY KOD
// Użyj promises lub async/await (będzie w Tygodniu 3)
```

### Błąd 4: Encoding

```javascript
// ❌ BŁĄD
fs.readFile('plik.txt', (err, data) => {
  console.log(data);  // Buffer, nie string!
});

// ✅ DOBRZE
fs.readFile('plik.txt', 'utf8', (err, data) => {
  console.log(data);  // String!
});
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Synchroniczne vs asynchroniczne czytanie  
✅ `fs.readFile()` i `fs.readFileSync()`  
✅ `fs.writeFile()` i `fs.appendFile()`  
✅ Pracy z katalogami  
✅ Kopiowanie, usuwanie, przenoszenie plików  
✅ Obsługę błędów w fs  
✅ Stworzył Logger moduł  

## 10. NASTĘPNA LEKCJA

**Lekcja 2.2: Moduł Path i OS**
- Obsługę ścieżek niezależnie od systemu
- Informacje o systemie (CPU, RAM, OS)
- Praktyczne narzędzia

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Jutro lub pojutrze