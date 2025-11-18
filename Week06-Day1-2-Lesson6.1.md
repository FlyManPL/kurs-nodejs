# TYDZIEŃ 6 - DZIEŃ 1-2: Wersjonowanie i lock files

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Rozumieć `package-lock.json` i `npm-shrinkwrap.json`
- Pracować z `npm ci` do produkcji
- Zarządzać wersjami pakietów w zespołach
- Unikać problemów z zależnościami
- Zabezpieczać reprodukowalność budów

## 2. CZAS POTRZEBNY

**40 minut** (10 min teoria + 30 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Command Prompt/Terminal
- Projekt z npm (z lekcji 5.x) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 package-lock.json - Dokładne wersje

```json
{
  "lockfileVersion": 2,
  "requires": true,
  "packages": {
    "": {
      "name": "my-app",
      "version": "1.0.0",
      "dependencies": {
        "express": "^4.18.2"
      }
    },
    "node_modules/express": {
      "version": "4.18.2",
      "resolved": "https://registry.npmjs.org/express/-/express-4.18.2.tgz",
      "integrity": "sha512-...",
      "dependencies": {
        "body-parser": "1.20.1",
        "...": "..."
      }
    }
  }
}
```

**Co robi package-lock.json:**
- ✅ Blokuje **dokładne wersje** (4.18.2, nie ^4.18.0)
- ✅ Blokuje wszystkie **sub-dependencies**
- ✅ Gwarantuje **reprodukowalność** budów
- ✅ Zmniejsza niespodzianki w zespołach

**Kiedy się zmienia:**
- `npm install <package>` - dodanie nowego
- `npm update` - aktualizacja istniejących
- Ręczna edycja package.json

### 4.2 npm ci vs npm install

```bash
# npm install
npm install                    # Peut zainstalować nowe wersje
                              # Modyfikuje package-lock.json
                              # Szybciej dla developmentu

# npm ci (clean install)
npm ci                         # Dokładne wersje z lock file
                              # NIE modyfikuje package-lock.json
                              # Wolniej ale bardziej bezpiecznie
                              # DO PRODUKCJI!
```

**Porównanie:**

| Aspekt | npm install | npm ci |
|--------|---|---|
| Modyfikuje lock file | ✅ TAK | ❌ NIE |
| Nowe wersje sub-deps | ✅ Możliwe | ❌ Nie |
| Szybkość | ⚡ Szybciej | 🐢 Wolniej |
| Przypadek użycia | Dev | Production |

### 4.3 npm-shrinkwrap.json

```bash
npm shrinkwrap
```

**Różnica od package-lock.json:**
- Jest komitowany do Gita domyślnie
- Wersja dla publikowanych pakietów
- Używany przez `npm install` (nawet bez lock file)

### 4.4 Problemy i rozwiązania

```
Problem: "Działa u mnie, ale nie u nich!"
↓
Przyczyna: Różne wersje pakietów
↓
Rozwiązanie: Commit package-lock.json + npm ci
```

## 5. KROK PO KROKU

### Krok 1: Przygotowanie projektu

```bash
# Stwórz nowy projekt
mkdir version-control
cd version-control

# Inicjalizuj npm
npm init -y

# Zainstaluj pakiety
npm install express axios lodash
```

**Output:**

```
added 50 packages, and audited 51 packages
```

**Sprawdź pliki:**

```bash
dir
# package.json
# package-lock.json  ← NOWY PLIK!
# node_modules/
```

### Krok 2: Sprawdzaj package-lock.json

```bash
# Otwórz w VSCode
code package-lock.json
```

**Zawartość:**

```json
{
  "name": "version-control",
  "version": "1.0.0",
  "lockfileVersion": 2,
  "requires": true,
  "packages": {
    "": {
      "name": "version-control",
      "version": "1.0.0",
      "dependencies": {
        "axios": "^1.6.0",
        "express": "^4.18.2",
        "lodash": "^4.17.21"
      }
    },
    "node_modules/express": {
      "version": "4.18.2",
      "resolved": "https://registry.npmjs.org/express/-/express-4.18.2.tgz",
      "integrity": "sha512-xxx..."
    }
    // ... więcej pakietów
  }
}
```

### Krok 3: Scenariusz zespołowy

**Scenariusz:**
```
Developer A: Zainstaluje express
Developer B: Klonuje repo
Developer C: Uruchamia aplikację
```

**Krok 3a: Developer A - instaluje**

```bash
# A zainstaluje
npm install express@^4.18.0

# package.json:
{
  "dependencies": {
    "express": "^4.18.0"  // Może być 4.18.1, 4.18.2, 4.19.0 itd!
  }
}

# package-lock.json:
"express": {
  "version": "4.18.2"  // Dokładnie ta wersja
}

# Commit obu plików!
git add package.json package-lock.json
git commit -m "Add express"
```

**Krok 3b: Developer B - klonuje i instaluje**

```bash
# B klonuje repo
git clone <repo>
cd <project>

# ❌ BŁĄD - npm install może zainstalować inną wersję!
npm install
# Mogą zainstalować się np. 4.19.0 zamiast 4.18.2

# ✅ DOBRZE - npm ci instaluje dokładne wersje
npm ci
# Zainstaluje DOKŁADNIE 4.18.2 z lock file
```

### Krok 4: Symuluj zespół

```bash
# Stwórz folder dla "Developer A"
mkdir dev-a
cd dev-a
npm init -y
npm install express lodash

# Commit
git init
git add .
git commit -m "Initial setup"
cd ..

# Stwórz folder dla "Developer B"
mkdir dev-b
cd dev-b

# Klonuj (symuluj)
xcopy /s /e ../dev-a/* .

# Ustawienie od zera (bez node_modules)
rm /s node_modules

# ❌ npm install (może być różne)
# npm install

# ✅ npm ci (dokładne)
npm ci

# Sprawdź wersje
npm list express
```

### Krok 5: Lock file w GitHubie

**Plik: `.gitignore`**

```
node_modules/
.env
.DS_Store
```

**Commit powinien zawierać:**

```bash
git add package.json package-lock.json
git add .gitignore

# Sprawdź co będzie commitowane
git status
# On branch main
# Changes to be committed:
#   new file:   package.json
#   new file:   package-lock.json
#   new file:   .gitignore
#   (NOT node_modules!)

git commit -m "Initial npm setup"
git push
```

### Krok 6: npm-shrinkwrap

```bash
# Stwórz shrinkwrap (dla publikowanych pakietów)
npm shrinkwrap

# Twórz npm-shrinkwrap.json
# Zawiera te same info co package-lock.json
# Ale inaczej traktowany przez npm
```

### Krok 7: Aktualizacja wersji

```bash
# Zaktualizuj express
npm install express@^4.19.0

# package.json: "express": "^4.19.0"
# package-lock.json: "version": "4.19.0"

# Innymi słowy: zarówno package.json i lock file mogą się zmienić

# Commit:
git add package.json package-lock.json
git commit -m "Update express to 4.19.0"
```

### Krok 8: Scenario problemu

```bash
# Problem: Ktoś zmienił package.json ale zapomniał commitować lock file

# package.json: "express": "^4.19.0"
# Ale lock file stary: "version": "4.18.2"

# Teraz:
npm ci
# Błąd! Konflikt między package.json i lock file

# Rozwiązanie:
npm install
# Zaktualizuje lock file
git add package-lock.json
git commit -m "Update lock file"
```

## 6. KOD DO SKOPIOWANIA

### GitHub Workflow - Best Practices

```bash
# 1. Klonowanie projektu
git clone <repo>
cd <project>

# 2. Instalacja (produkcja)
npm ci

# 3. Jeśli trzeba dodać pakiet (development)
npm install <package>

# 4. Commit (zawsze commit lock file!)
git add package.json package-lock.json
git commit -m "Add <package>"
git push

# 5. Inny deweloper pobiera zmiany
git pull
npm ci
```

### package.json + .gitignore - Szablony

**package.json:**

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "description": "My app",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "mocha",
    "ci": "npm ci"
  },
  "dependencies": {
    "express": "^4.18.2",
    "axios": "^1.6.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.1",
    "mocha": "^10.0.0"
  }
}
```

**.gitignore:**

```
node_modules/
.env
.env.local
.DS_Store
*.log
dist/
build/
coverage/
.vscode/settings.json
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Commit lock file

1. Stwórz projekt
2. Zainstaluj 3 pakiety
3. Sprawdź package-lock.json
4. Commit do Git

### Ćwiczenie 2: Scenariusz zespołowy

1. Stwórz folder "team-repo"
2. Zainstaluj pakiety
3. Stwórz Git repo
4. Commit package.json i lock file
5. Symuluj drugiego dewelopera: `npm ci`

### Ćwiczenie 3: Aktualizacja

1. Zmień wersję pakietu w package.json
2. Uruchom `npm install`
3. Obserwuj zmiany w lock file
4. Commit zmian

## 8. CZĘSTE BŁĘDY

### Błąd 1: Brakujący lock file

```bash
# ❌ BŁĄD - commit bez lock file
git add package.json
git commit -m "Add packages"
# Inny deweloper: npm install
# Mogą zainstalować się inne wersje!

# ✅ DOBRZE
git add package.json package-lock.json
git commit -m "Add packages"
```

### Błąd 2: Manualnie edytowany lock file

```bash
# ❌ NIE RÓB
# Ręczna edycja package-lock.json w edytorze!

# ✅ ZAWSZE
npm install
# npm automatycznie aktualizuje lock file
```

### Błąd 3: Konflikt w lock file

```bash
# ❌ BŁĄD - merge conflict
# conflict in package-lock.json

# ✅ ROZWIĄZANIE
npm install
# npm rozwiąże konflikt automatycznie
git add package-lock.json
git commit
```

### Błąd 4: npm install w CI/CD

```bash
# ❌ BŁĄD w CI/CD pipeline
npm install
# Mogą zainstalować się nowe wersje!

# ✅ DOBRZE w CI/CD
npm ci
# Dokładne wersje z lock file
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ package-lock.json - blokuje dokładne wersje  
✅ npm ci - instalacja w produkcji  
✅ npm install - instalacja w developmentu  
✅ Różnica między nimi  
✅ Scenario zespołowy  
✅ Git workflow z lock file  

## 10. NASTĘPNA LEKCJA

**Lekcja 6.2: Środowisko i konfiguracja**
- `.npmrc` - konfiguracja npm
- Registry i private packages
- Autentykacja (auth tokens)

---

**Godzina**: 40 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4