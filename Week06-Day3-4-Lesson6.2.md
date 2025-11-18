# TYDZIEŃ 6 - DZIEŃ 3-4: Środowisko i konfiguracja

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Konfigurować npm za pomocą `.npmrc`
- Pracować z registrami (registry)
- Zarządzać private packages
- Ustawiać autentykację (auth tokens)
- Konfigurować scopes

## 2. CZAS POTRZEBNY

**45 minut** (10 min teoria + 35 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- VSCode
- Command Prompt/Terminal
- Konto na npmjs.com (opcjonalnie) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 .npmrc - Plik konfiguracji npm

```ini
# ~/.npmrc (home directory)
# lub
# ./.npmrc (w projekcie)

registry=https://registry.npmjs.org/
email=user@example.com
author-name=Your Name
save-exact=true
loglevel=warn
```

**Poziomy .npmrc (priorytet):**

```
1. Command line flags (najwyższy priorytet)
2. .npmrc w projekcie
3. ~/.npmrc (user home)
4. /etc/npmrc (global)
5. Defaults npm (najniższy)
```

### 4.2 Registry - Gdzie pobrać pakiety

**Domyślny:**

```bash
registry=https://registry.npmjs.org/
```

**Private registry:**

```bash
registry=https://moja-firma.artifactory.com/artifactory/npm/
```

**Scoped packages:**

```bash
@mycompany:registry=https://private.registry.com/npm/
```

### 4.3 Autentykacja - Auth tokens

```bash
# Przechowuj token w .npmrc
//registry.npmjs.org/:_authToken=npm_xxxxxxxxxxxxx

# Lub użyj npm login
npm login
```

### 4.4 Zmienne środowiskowe

```bash
# Zamiast hardcoded auth w .npmrc
npm config set <key> <value>

# Lub environment variables
NPM_TOKEN=npm_xxxxx
```

## 5. KROK PO KROKU

### Krok 1: Sprawdź aktualną konfigurację

```bash
# Wyświetl ALL config
npm config list

# Output:
# global config from /Users/username/.npmrc:
#
# ; "builtin" config from /usr/local/lib/node_modules/npm/npmrc
# registry = "https://registry.npmjs.org/"
# ...
```

**Lub konkretną wartość:**

```bash
npm config get registry
# https://registry.npmjs.org/

npm config get email
# (nie ustawione)
```

### Krok 2: Tworzenie lokalnego .npmrc

**Plik: `.npmrc` (w projekcie)**

```ini
# Podstawowa konfiguracja
registry=https://registry.npmjs.org/
author-name=Your Name
author-email=your.email@example.com

# Bezpieczeństwo
save-exact=false
audit=true

# Logowanie
loglevel=info

# Inne
node-version=v18.0.0
```

**Ustawienie:**

```bash
# Przejdź do folderu projektu
cd my-project

# Stwórz .npmrc
type nul > .npmrc  # Windows
touch .npmrc        # Linux/Mac

# Edytuj w VSCode
code .npmrc
```

### Krok 3: Konfiguracja użytkownika

```bash
# Ustaw globalnie
npm config set email your.email@example.com
npm config set author-name "Your Name"

# Verify
npm config get email
npm config get author-name

# Wyświetl plik
type %USERPROFILE%\.npmrc  # Windows
cat ~/.npmrc                 # Linux/Mac
```

### Krok 4: Zmiana registry

**Scenario: Używaj internal registry dla pewnych pakietów**

```bash
# Zmień default registry
npm config set registry https://my-private-registry.com/

# Verify
npm config get registry

# Lub tymczasowo (dla jednej komendy)
npm install --registry https://registry.npmjs.org/ lodash

# Wróć do publicznego
npm config set registry https://registry.npmjs.org/
```

### Krok 5: Scoped packages

**Scenario: Twoja firma ma private scope `@mycompany`**

**Konfiguracja:**

```bash
# .npmrc
@mycompany:registry=https://private-registry.mycompany.com/
```

**Teraz:**

```bash
# Public packages (default registry)
npm install express

# Scoped packages (private registry)
npm install @mycompany/internal-utils
```

### Krok 6: Autentykacja - Login

```bash
# Zaloguj się na npmjs.com
npm login

# Poprosi o:
# Username: your-username
# Password: your-password
# Email (this IS public): your@email.com

# Generuje token i zapisuje w ~/.npmrc
cat ~/.npmrc
# //registry.npmjs.org/:_authToken=npm_xxxxxxxxxxxxxxxxxxxxxxxx
```

**Output:**

```
Logged in on https://registry.npmjs.org/.
```

### Krok 7: Auth token - Podejście bezpieczne

**Scenariusz produkcji:**

```bash
# Nie rób tego!
// .npmrc
//registry.npmjs.org/:_authToken=npm_xxxxx  ← Widoczne!

# Zrób to!
# .npmrc
//registry.npmjs.org/:_authToken=${NPM_TOKEN}

# Environment variable
export NPM_TOKEN=npm_xxxxx  (Linux/Mac)
set NPM_TOKEN=npm_xxxxx      (Windows)

# Albo w .env (z dotenv)
NPM_TOKEN=npm_xxxxx
```

**W GitHub Actions:**

```yaml
- name: Install packages
  env:
    NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
  run: npm ci
```

### Krok 8: Konfiguracja proxy

**Scenariusz: Jesteś za corporate proxy**

```bash
# .npmrc
proxy=http://proxy.company.com:8080
https-proxy=http://proxy.company.com:8080
strict-ssl=false  # Ostrożnie!
```

### Krok 9: Ustawienia per-package

```bash
# Różne registry dla różnych package'ów
npm config set @angular:registry https://angular-registry.com/
npm config set @babel:registry https://babel-registry.com/

# Teraz:
npm install @angular/core    # Z angular-registry
npm install @babel/core      # Z babel-registry
npm install express          # Z default registry
```

### Krok 10: Czyszczenie

```bash
# Usuń konkretne ustawienie
npm config delete email
npm config delete registry

# Wróć do defaults
npm config set registry https://registry.npmjs.org/

# Logout
npm logout
```

## 6. KOD DO SKOPIOWANIA

### Szablon: Kompletny .npmrc

```ini
# .npmrc - Full Configuration Example

# Registry
registry=https://registry.npmjs.org/
@mycompany:registry=https://private-registry.mycompany.com/

# Metadata
author-name=Your Name
author-email=your@example.com
author-url=https://yourwebsite.com/

# Versioning
save-exact=false
save-prefix=^

# Logging
loglevel=warn
audit=true

# Performance
fetch-timeout=30000
fetch-retry-mintimeout=10000
fetch-retry-maxtimeout=120000

# Security
strict-ssl=true
```

### Scenariusz: Private package

```bash
# 1. Konfiguracja
npm config set @mycompany:registry https://my-registry.com/

# 2. Login
npm login --scope=@mycompany

# 3. Instalacja
npm install @mycompany/my-package

# 4. Publikacja (z tego scope)
npm publish --access=restricted
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Stwórz .npmrc

1. W projekcie stwórz `.npmrc`
2. Dodaj author-name i author-email
3. Sprawdź z `npm config list`

### Ćwiczenie 2: Login i verify

1. Zaloguj się: `npm login`
2. Sprawdź ~/.npmrc
3. Logout: `npm logout`

### Ćwiczenie 3: Scoped packages

1. Ustaw scope: `npm config set @test:registry https://...`
2. Zmień na domyślny registry
3. Verify obie konfiguracje

## 8. CZĘSTE BŁĘDY

### Błąd 1: Hardcoded auth token

```ini
# ❌ BŁĄD - token widoczny!
//registry.npmjs.org/:_authToken=npm_xxxxx

# ✅ DOBRZE - z env variable
//registry.npmjs.org/:_authToken=${NPM_TOKEN}
```

### Błąd 2: .npmrc commitowany

```bash
# ❌ BŁĄD
git add .npmrc
git commit -m "Add config"
# Auth token w Git!

# ✅ DOBRZE
echo ".npmrc" >> .gitignore
git add .gitignore
```

### Błąd 3: Wrong registry

```bash
# ❌ BŁĄD - Private package z public registry
npm install @mycompany/private-package
# Nie znajdzie!

# ✅ DOBRZE - Ustaw scope
npm config set @mycompany:registry https://private-registry.com/
npm install @mycompany/private-package
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ .npmrc - plik konfiguracji npm  
✅ Registry - gdzie pobierać pakiety  
✅ Scoped packages - @scope/package  
✅ Autentykacja - auth tokens  
✅ Bezpieczeństwo - environment variables  
✅ Private registry  

## 10. NASTĘPNA LEKCJA

**Lekcja 6.3: Publikowanie własnych pakietów**
- Przygotowanie pakietu
- `npm publish`
- Licencje i dokumentacja
- Semantic versioning w praktyce

---

**Godzina**: 45 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6