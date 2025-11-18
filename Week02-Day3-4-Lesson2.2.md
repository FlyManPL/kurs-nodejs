# TYDZIEŃ 2 - DZIEŃ 3-4: Moduł Path i OS

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Pracować ze ścieżkami niezależnie od systemu operacyjnego
- Używać `path.join()`, `path.resolve()`, `path.basename()`
- Pobierać informacje systemowe (OS, CPU, pamięć)
- Pisać kod przenośny między Windows, Linux, macOS
- Debugować informacje o systemie

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js zainstalowany ✅
- VSCode
- Command Prompt
- Wiedza z lekcji 2.1 ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Problem ze ścieżkami

**Windows:**
```
C:\Users\Alice\Documents\project\app.js
```

**Linux/Mac:**
```
/home/alice/documents/project/app.js
```

**Różne separatory!**
- Windows: `\`
- Linux/Mac: `/`

### 4.2 Rozwiązanie: Moduł Path

```javascript
const path = require('path');

// ❌ Zły kod (tylko Windows)
const file = 'data\\users.txt';

// ✅ Dobry kod (wszędzie działa)
const file = path.join('data', 'users.txt');
```

### 4.3 Funkcje path

| Funkcja | Cel | Zwraca |
|---------|-----|--------|
| `path.join()` | Łączy ścieżki | Ścieżka względna |
| `path.resolve()` | Ścieżka bezwzględna | Pełna ścieżka |
| `path.basename()` | Nazwa pliku | `app.js` |
| `path.dirname()` | Katalog | `/home/alice/` |
| `path.extname()` | Rozszerzenie | `.js` |
| `path.parse()` | Rozbij ścieżkę | Obiekt |
| `path.sep` | Separator systemu | `\` lub `/` |

### 4.4 Czym jest Moduł OS?

OS = Operating System

Daje dostęp do informacji o systemie:
- System operacyjny (Windows, Linux, macOS)
- CPU (liczba rdzeni)
- Pamięć (RAM dostępna)
- User info (login, home dir)
- Uptime (jak długo system działa)

```
OS
├── platform() → 'win32', 'linux', 'darwin'
├── arch() → 'x64', 'arm64'
├── cpus() → tablica procesorów
├── totalmem() → całkowita RAM
├── freemem() → wolna RAM
├── uptime() → czas w sekundach
└── userInfo() → user details
```

## 5. KROK PO KROKU

### Projekt: System Info Dashboard

**Cel:** Aplikacja pokazująca informacje systemowe

### Krok 1: Praca ze ścieżkami

**Plik:** `1-path-demo.js`

```javascript
const path = require('path');

console.log('=== MODUŁ PATH ===\n');

// 1. path.join() - łączy ścieżki
console.log('--- path.join() ---');
const filePath = path.join('data', 'users', 'alice.json');
console.log('path.join("data", "users", "alice.json")');
console.log('Wynik:', filePath);
console.log('(Pracuje na każdym systemie!)');

// 2. path.resolve() - ścieżka bezwzględna
console.log('\n--- path.resolve() ---');
const absolute = path.resolve('data', 'users', 'alice.json');
console.log('Ścieżka bezwzględna:', absolute);

// 3. path.basename() - nazwa pliku
console.log('\n--- path.basename() ---');
const fileName = path.basename('/home/alice/app.js');
console.log('Nazwa pliku:', fileName); // app.js

// 4. path.dirname() - katalog
console.log('\n--- path.dirname() ---');
const dir = path.dirname('/home/alice/app.js');
console.log('Katalog:', dir); // /home/alice

// 5. path.extname() - rozszerzenie
console.log('\n--- path.extname() ---');
const ext = path.extname('document.pdf');
console.log('Rozszerzenie:', ext); // .pdf

// 6. path.parse() - rozbij ścieżkę
console.log('\n--- path.parse() ---');
const parsed = path.parse('/home/alice/app.js');
console.log('Sparsowana ścieżka:');
console.log('root:', parsed.root);
console.log('dir:', parsed.dir);
console.log('base:', parsed.base);
console.log('name:', parsed.name);
console.log('ext:', parsed.ext);

// 7. path.sep - separator
console.log('\n--- path.sep ---');
console.log('Separator na tym systemie:', path.sep);
console.log('(Windows: \\, Linux: /)');

// 8. __dirname - bieżący katalog
console.log('\n--- __dirname ---');
console.log('Katalog tego pliku:', __dirname);

// 9. __filename - pełna ścieżka tego pliku
console.log('\n--- __filename ---');
console.log('Pełna ścieżka:', __filename);
```

**Uruchomienie:**
```bash
node 1-path-demo.js
```

### Krok 2: OS informacje

**Plik:** `2-os-demo.js`

```javascript
const os = require('os');

console.log('=== MODUŁ OS ===\n');

// 1. Platform (system operacyjny)
console.log('--- Platform ---');
const platform = os.platform();
console.log('System operacyjny:', platform);
console.log('(win32=Windows, linux=Linux, darwin=macOS)');

// 2. Architektura
console.log('\n--- Architektura ---');
const arch = os.arch();
console.log('Architektura:', arch);
console.log('(x64=64-bitowy, x32=32-bitowy, arm64=ARM)');

// 3. CPU
console.log('\n--- Procesory ---');
const cpus = os.cpus();
console.log('Liczba rdzeni:', cpus.length);
console.log('Model CPU:', cpus[0].model);
console.log('Szybkość:', cpus[0].speed, 'MHz');

// 4. Pamięć RAM
console.log('\n--- Pamięć ---');
const totalMem = os.totalmem();
const freeMem = os.freemem();
const usedMem = totalMem - freeMem;

console.log('Całkowita RAM:', Math.round(totalMem / 1024 / 1024 / 1024), 'GB');
console.log('Wolna RAM:', Math.round(freeMem / 1024 / 1024 / 1024), 'GB');
console.log('Użyta RAM:', Math.round(usedMem / 1024 / 1024 / 1024), 'GB');

const percentUsed = Math.round((usedMem / totalMem) * 100);
console.log('Użycie:', percentUsed + '%');

// 5. Uptime (czas pracy systemu)
console.log('\n--- Uptime ---');
const uptimeSeconds = os.uptime();
const uptimeHours = Math.floor(uptimeSeconds / 3600);
const uptimeMinutes = Math.floor((uptimeSeconds % 3600) / 60);
console.log('System uruchomiony:', uptimeHours, 'h', uptimeMinutes, 'min');

// 6. Home directory
console.log('\n--- Home Directory ---');
console.log('Home:', os.homedir());

// 7. Username
console.log('\n--- Username ---');
const userInfo = os.userInfo();
console.log('Użytkownik:', userInfo.username);
console.log('UID:', userInfo.uid);
console.log('GID:', userInfo.gid);

// 8. End of line
console.log('\n--- End of Line (EOL) ---');
console.log('EOL na tym systemie:', JSON.stringify(os.EOL));
```

**Uruchomienie:**
```bash
node 2-os-demo.js
```

### Krok 3: Praktyczne zastosowanie

**Plik:** `3-system-info.js`

```javascript
const os = require('os');
const path = require('path');
const fs = require('fs');

console.log('╔════════════════════════════════════╗');
console.log('║   INFORMACJE SYSTEMOWE (SysInfo)   ║');
console.log('╚════════════════════════════════════╝\n');

// Zbierz wszystkie informacje
const sysInfo = {
  timestamp: new Date().toISOString(),
  platform: os.platform(),
  arch: os.arch(),
  cpus: {
    count: os.cpus().length,
    model: os.cpus()[0]?.model || 'Unknown'
  },
  memory: {
    total: Math.round(os.totalmem() / 1024 / 1024 / 1024) + ' GB',
    free: Math.round(os.freemem() / 1024 / 1024 / 1024) + ' GB',
    used: Math.round((os.totalmem() - os.freemem()) / 1024 / 1024 / 1024) + ' GB'
  },
  uptime: {
    seconds: os.uptime(),
    formatted: formatUptime(os.uptime())
  },
  user: {
    username: os.userInfo().username,
    home: os.homedir()
  }
};

// Wyświetl pięknie
console.log('📊 PLATFORMA I SPRZĘT');
console.log('━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━');
console.log(`System operacyjny: ${sysInfo.platform}`);
console.log(`Architektura: ${sysInfo.arch}`);
console.log(`CPU: ${sysInfo.cpus.count} rdzeni (${sysInfo.cpus.model})`);

console.log('\n💾 PAMIĘĆ RAM');
console.log('━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━');
console.log(`Całkowita: ${sysInfo.memory.total}`);
console.log(`Wolna: ${sysInfo.memory.free}`);
console.log(`Użyta: ${sysInfo.memory.used}`);

console.log('\n⏱️  UPTIME');
console.log('━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━');
console.log(`${sysInfo.uptime.formatted}`);

console.log('\n👤 UŻYTKOWNIK');
console.log('━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━');
console.log(`Username: ${sysInfo.user.username}`);
console.log(`Home: ${sysInfo.user.home}`);

// Zapisz do pliku JSON
const reportPath = path.join('reports', 'sysinfo.json');
const reportDir = path.dirname(reportPath);

if (!fs.existsSync(reportDir)) {
  fs.mkdirSync(reportDir, { recursive: true });
}

fs.writeFileSync(reportPath, JSON.stringify(sysInfo, null, 2));
console.log(`\n✅ Raport zapisany: ${reportPath}`);

// Helper - formatuj uptime
function formatUptime(seconds) {
  const days = Math.floor(seconds / 86400);
  const hours = Math.floor((seconds % 86400) / 3600);
  const minutes = Math.floor((seconds % 3600) / 60);
  
  return `${days}d ${hours}h ${minutes}m`;
}
```

**Uruchomienie:**
```bash
node 3-system-info.js
```

### Krok 4: File organizer (praktyka path + os)

**Plik:** `4-file-organizer.js`

```javascript
const fs = require('fs');
const path = require('path');
const os = require('os');

console.log('=== FILE ORGANIZER ===\n');

// Analiza folderu
const folderToAnalyze = '.';

console.log(`Analizuję folder: ${path.resolve(folderToAnalyze)}`);
console.log(`Platform: ${os.platform()}`);
console.log(`User: ${os.userInfo().username}\n`);

// Przeczytaj zawartość
fs.readdir(folderToAnalyze, (err, files) => {
  if (err) {
    console.error('❌ Błąd:', err);
    return;
  }

  console.log('--- Pliki w folderze ---');
  
  files.forEach((file) => {
    const fullPath = path.join(folderToAnalyze, file);
    const stat = fs.statSync(fullPath);
    
    // Pobierz informacje
    const isDir = stat.isDirectory();
    const size = stat.size;
    const ext = path.extname(file);
    const name = path.basename(file, ext);
    
    // Typ
    let type = 'FILE';
    if (isDir) type = 'DIR';
    else if (ext === '.js') type = 'JS';
    else if (ext === '.json') type = 'JSON';
    else if (ext === '.txt') type = 'TXT';
    
    // Wyświetl
    const icon = isDir ? '📁' : '📄';
    const sizeStr = isDir ? '-' : `${Math.round(size / 1024)}KB`;
    
    console.log(`${icon} ${file.padEnd(30)} ${type.padEnd(6)} ${sizeStr}`);
  });
});
```

**Uruchomienie:**
```bash
node 4-file-organizer.js
```

## 6. KOD DO SKOPIOWANIA

### Szablon: Safe Path Helper

```javascript
const path = require('path');
const fs = require('fs');

class PathHelper {
  static join(...parts) {
    return path.join(...parts);
  }

  static resolve(...parts) {
    return path.resolve(...parts);
  }

  static getFileInfo(filePath) {
    return {
      name: path.basename(filePath),
      ext: path.extname(filePath),
      dir: path.dirname(filePath),
      full: path.resolve(filePath)
    };
  }

  static ensureDir(dirPath) {
    if (!fs.existsSync(dirPath)) {
      fs.mkdirSync(dirPath, { recursive: true });
    }
  }
}

module.exports = PathHelper;
```

### Szablon: System Monitor

```javascript
const os = require('os');

class SystemMonitor {
  static getSystemInfo() {
    return {
      platform: os.platform(),
      arch: os.arch(),
      cpuCount: os.cpus().length,
      totalRAM: Math.round(os.totalmem() / 1024 / 1024 / 1024),
      freeRAM: Math.round(os.freemem() / 1024 / 1024 / 1024),
      user: os.userInfo().username
    };
  }

  static getMemoryUsage() {
    const total = os.totalmem();
    const free = os.freemem();
    const used = total - free;
    return {
      total,
      free,
      used,
      percentUsed: Math.round((used / total) * 100)
    };
  }
}

module.exports = SystemMonitor;
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Path manipulator

Stwórz funkcje do:
- Zwrócenia nazwy pliku bez rozszerzenia
- Zwrócenia rozszerzenia pliku
- Połączenia ścieżek bezpiecznie

### Ćwiczenie 2: RAM Monitor

Monitoruj wolną RAM co 5 sekund i wyświetl:
```
Free RAM: 8 GB (60%)
Free RAM: 7 GB (55%)
...
```

### Ćwiczenie 3: Systemowy raport

Utwórz raport CSV z informacjami systemowymi:
```csv
Timestamp,Platform,CPUs,TotalRAM,FreeRAM
2024-01-01,win32,8,16GB,8GB
```

## 8. CZĘSTE BŁĘDY

### Błąd 1: Hardcoded separatory

```javascript
// ❌ BŁĄD
const file = 'data\\users.json';  // Tylko Windows!

// ✅ DOBRZE
const file = path.join('data', 'users.json');
```

### Błąd 2: Brak path.resolve()

```javascript
// ❌ Łatwe się pomylić
fs.readFile('data.txt', ...);

// ✅ Bezpieczniej
fs.readFile(path.join(__dirname, 'data.txt'), ...);
```

### Błąd 3: Ignorowanie os.platform()

```javascript
// ❌ Błąd - koniec linii różny!
const content = 'linia1\nlinia2';

// ✅ Dobrze
const content = 'linia1' + os.EOL + 'linia2';
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Pracę ze ścieżkami (`path.join()`, `path.resolve()`)  
✅ Funkcje path (`basename()`, `dirname()`, `extname()`)  
✅ Informacje systemowe (OS, CPU, pamięć)  
✅ Monitorowanie zasobów  
✅ Kod przenośny między systemami  

## 10. NASTĘPNA LEKCJA

**Lekcja 2.3: Moduł HTTP i Events**
- Tworzenie HTTP serwera
- EventEmitter
- Custom zdarzenia

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Za 1-2 dni