# TYDZIEŃ 5 - DZIEŃ 3-4: Instalacja pakietów

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Instalować pakiety z npm
- Rozróżniać dependencies i devDependencies
- Pracować z node_modules i package-lock.json
- Aktualizować pakiety
- Usuwać pakiety

## 2. CZAS POTRZEBNY

**40 minut** (10 min teoria + 30 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Command Prompt/Terminal
- Projekt z package.json (z lekcji 5.1) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 npm install - Instalacja pakietów

```bash
# Zainstaluj pakiet (dodaj do dependencies)
npm install <package-name>

# Zainstaluj jako devDependency
npm install <package-name> --save-dev

# Zainstaluj WSZYSTKIE z package.json
npm install

# Krótsza forma
npm i <package>              # install
npm i -D <package>           # install --save-dev
```

### 4.2 Dependencies vs devDependencies

```json
{
  "dependencies": {
    "express": "^4.18.0"     // ← Potrzebne do produkcji
  },
  "devDependencies": {
    "mocha": "^10.0.0"       // ← Tylko do developmentu
  }
}
```

**Production** (node_modules):
- express (serwer web)
- axios (HTTP requesty)
- dotenv (zmienne env)
- mongodb (baza danych)

**Development** (node_modules, ale nie ship'uje się):
- mocha (testing)
- jest (testing)
- eslint (code linting)
- nodemon (auto restart)

### 4.3 node_modules i package-lock.json

```
my-project/
├── node_modules/           ← ⚠️ DUŻY FOLDER (~200MB+)
├── package.json            ← Definicja projektów
├── package-lock.json       ← Zablokowane wersje pakietów
└── index.js
```

**node_modules**: 
- Zawiera ALL pakiety + ich zależności
- Nie commituj do Git!
- Zignoruj w `.gitignore`

**package-lock.json**:
- Blokuje dokładne wersje
- Commituj do Git
- `npm ci` zamiast `npm install` do produkcji

### 4.4 Wersjonowanie pakietów

```
npm install express@4.18.0     // Dokładna wersja
npm install express@^4.18.0    // Caret (^) - minor updates
npm install express@~4.18.0    // Tilde (~) - patch updates
npm install express@latest     // Najnowsza
```

| Operator | Zakres | Przykład |
|----------|--------|---------|
| `^4.18.0` | 4.18.0 - <5.0.0 | Pozwala MINOR i PATCH |
| `~4.18.0` | 4.18.0 - <4.19.0 | Pozwala tylko PATCH |
| `4.18.0` | Dokładnie 4.18.0 | Dokładna wersja |
| `*` | Najnowsza | Dowolna wersja |

## 5. KROK PO KROKU

### Krok 1: Przygotowanie projektu

```bash
# Stwórz nowy projekt
mkdir npm-packages
cd npm-packages

# Inicjalizuj npm
npm init -y

# Otwórz w VSCode
code .
```

### Krok 2: Instalacja pakietu - Production

```bash
# Zainstaluj popular pakiet lodash
npm install lodash

# Zobaczysz output:
# added 1 package, and audited 2 packages in 3s
# found 0 vulnerabilities
```

**Co się stało:**
1. Pobrano pakiet `lodash` z npm registry
2. Zainstalowano w `node_modules/`
3. Dodano do `package.json` → dependencies
4. Stworzono `package-lock.json`

**Sprawdź package.json:**

```json
{
  "name": "npm-packages",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "lodash": "^4.17.21"      // ← Dodano!
  }
}
```

### Krok 3: Instalacja devDependency

```bash
# Zainstaluj nodemon (do auto-restartu)
npm install --save-dev nodemon

# Lub krócej
npm i -D nodemon
```

**package.json teraz zawiera:**

```json
{
  "dependencies": {
    "lodash": "^4.17.21"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"       // ← Tu!
  }
}
```

### Krok 4: Instalacja wielu pakietów

```bash
# Za jednym razem
npm install express axios moment

# Lub dev packages
npm install -D mocha chai
```

### Krok 5: Użycie zainstalowanego pakietu

**Plik: `index.js`**

```javascript
// Import zainstalowanych pakietów
const _ = require('lodash');

// Użyj lodash funkcji
const numbers = [1, 2, 3, 4, 5];
const shuffled = _.shuffle(numbers);
console.log('Oryginalne:', numbers);
console.log('Pomieszane:', shuffled);

// Wynik:
// Oryginalne: [ 1, 2, 3, 4, 5 ]
// Pomieszane: [ 3, 1, 5, 2, 4 ]
```

**Uruchom:**

```bash
node index.js
```

### Krok 6: Aktualizacja pakietów

```bash
# Sprawdź które pakiety mają update
npm outdated

# Aktualizuj wszystkie
npm update

# Aktualizuj konkretny pakiet
npm update lodash

# Aktualizuj do najnowszej wersji
npm install lodash@latest
```

### Krok 7: Usuwanie pakietu

```bash
# Odinstaluj pakiet
npm uninstall lodash

# Lub krócej
npm rm lodash

# Z devDependencies
npm uninstall --save-dev nodemon
```

### Krok 8: Reinstalacja wszystkich

```bash
# Jeśli node_modules się złamał lub usunąłeś
npm install

# Lub do produkcji (dokładne wersje)
npm ci
```

## 6. KOD DO SKOPIOWANIA

### index.js - Korzystanie z pakietów

```javascript
// Zainstaluj: npm install lodash moment axios

const _ = require('lodash');
const moment = require('moment');
const axios = require('axios');

// Lodash - utility functions
const arr = [3, 1, 4, 1, 5, 9];
console.log('Sorted:', _.sortBy(arr));

// Moment - data i czas
const now = moment();
console.log('Current date:', now.format('YYYY-MM-DD'));

// Axios - HTTP requesty
axios.get('https://jsonplaceholder.typicode.com/posts/1')
  .then(response => console.log('Post:', response.data.title))
  .catch(err => console.error(err));
```

### package.json - Zawartość po instalacji

```json
{
  "name": "npm-packages",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "axios": "^1.6.0",
    "lodash": "^4.17.21",
    "moment": "^2.29.4"
  },
  "devDependencies": {
    "mocha": "^10.2.0",
    "nodemon": "^3.0.1"
  }
}
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Instaluj i używaj

Zainstaluj `uuid` package i użyj do generowania losowych ID:

```bash
npm install uuid
```

```javascript
const { v4: uuidv4 } = require('uuid');
console.log('ID:', uuidv4());  // xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### Ćwiczenie 2: Dependencies vs DevDependencies

Zainstaluj:
- **Production**: `axios` (HTTP)
- **Dev**: `nodemon` (auto-restart)

Sprawdź package.json i zrozum różnicę.

### Ćwiczenie 3: Aktualizuj pakiety

Uruchom `npm outdated` i zaktualizuj co najmniej 1 pakiet.

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie zainstalowania

```javascript
// ❌ BŁĄD
const axios = require('axios');  // Ale nie zainstalowałem!
// Error: Cannot find module 'axios'

// ✅ DOBRZE
// Najpierw: npm install axios
const axios = require('axios');
```

### Błąd 2: --save-dev dla production

```bash
# ❌ BŁĄD
npm install express --save-dev  // Dev package!

# ✅ DOBRZE
npm install express             // Production package!
```

### Błąd 3: Commit node_modules

```bash
# ❌ NIGDY
git add node_modules/
git commit -m "Added node_modules"  // ~200MB!

# ✅ DOBRZE
echo "node_modules/" > .gitignore
git add package.json package-lock.json
```

### Błąd 4: npm install vs npm ci

```bash
# ❌ PRODUKCJA - może zainstalować nowe wersje!
npm install

# ✅ PRODUKCJA - dokładne wersje z lock file
npm ci
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ npm install - instalacja pakietów  
✅ Dependencies vs devDependencies  
✅ node_modules i package-lock.json  
✅ Wersjonowanie pakietów (^, ~, =)  
✅ npm update i npm outdated  
✅ npm uninstall - usuwanie  

## 10. NASTĘPNA LEKCJA

**Lekcja 5.3: Scripts i package.json**
- Definiowanie npm scripts
- `npm run <script>`
- Popularne skrypty: start, dev, test, build
- Parametry i zmienne

---

**Godzina**: 40 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6