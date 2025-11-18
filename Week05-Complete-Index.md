# 📚 TYDZIEŃ 5: KOMPLETNY PRZEWODNIK - NPM I PACKAGE.JSON

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 5.1 | Inicjalizacja projektu (npm init) | 35 min | Teoria + Praktyka |
| 3-4 | 5.2 | Instalacja pakietów | 40 min | Praktyka |
| 5-6 | 5.3 | Scripts i package.json | 45 min | Praktyka |
| 7 | 5.4 | Sesja praktyczna (Todo App) | 50 min | Projekt |
| **RAZEM** | | | **~2.5 godziny** | |

---

## 📖 LEKCJA 5.1: Inicjalizacja projektu

**Dokumenty:** [Week5-Day1-2-Lesson5.1.md](Week5-Day1-2-Lesson5.1.md)

### Co będziesz robić:
1. Uruchamiać `npm init` i `npm init -y`
2. Rozumieć strukturę package.json
3. Tworzyć nowy projekt Node.js
4. Konfigurować pola projektu
5. Pracować z semantycznym wersjonowaniem

### Główne koncepty:
- npm init - interaktywna inicjalizacja
- npm init -y - szybka inicjalizacja
- package.json struktura
- Semantyczne wersjonowanie (MAJOR.MINOR.PATCH)
- name, version, description, main pola

### Projekty/Ćwiczenia:
- hello-npm projekt
- quick-project z -y
- Edycja package.json
- 3 ćwiczenia

### Czas: **35 minut** (10 teoria + 25 praktyka)

---

## 📦 LEKCJA 5.2: Instalacja pakietów

**Dokumenty:** [Week5-Day3-4-Lesson5.2.md](Week5-Day3-4-Lesson5.2.md)

### Co będziesz robić:
1. Instalować pakiety z npm
2. Rozróżniać dependencies i devDependencies
3. Pracować z node_modules i package-lock.json
4. Aktualizować i usuwać pakiety
5. Zarządzać wersjami

### Główne koncepty:
- npm install - instalacja pakietów
- dependencies vs devDependencies
- node_modules (~200MB+)
- package-lock.json - blokowanie wersji
- Wersjonowanie: ^, ~, dokładne

### Projekty/Ćwiczenia:
- Instalacja: lodash, axios, moment
- Dependencies vs devDependencies
- npm outdated i npm update
- npm uninstall
- 3 ćwiczenia

### Czas: **40 minut** (10 teoria + 30 praktyka)

---

## 🚀 LEKCJA 5.3: Scripts i package.json

**Dokumenty:** [Week5-Day5-6-Lesson5.3.md](Week5-Day5-6-Lesson5.3.md)

### Co będziesz robić:
1. Definiować npm scripts
2. Uruchamiać skrypty z npm run
3. Tworzyć popularne skrypty
4. Wykorzystywać parametry
5. Automatyzować zadania

### Główne koncepty:
- npm scripts - automatyzacja
- npm start vs npm run start
- npm test (specjalne)
- Pre/Post hooks (pre*, post*)
- Sekwencyjne (&&) i równoległe (&)

### Projekty/Ćwiczenia:
- 5 podstawowych skryptów
- HTTP serwer z nodemon
- Pre/Post hooks demo
- Parametry w skryptach
- 3 ćwiczenia

### Czas: **45 minut** (10 teoria + 35 praktyka)

---

## 💎 LEKCJA 5.4: Sesja praktyczna

**Dokumenty:** [Week5-Day7-Lesson5.4.md](Week5-Day7-Lesson5.4.md)

### Co będziesz robić:
1. Tworzyć pełny projekt z npm init
2. Instalować popularne pakiety (express, axios, lodash, moment)
3. Konfigurować npm scripts
4. Pracować z zainstalowanymi pakietami
5. Stworzył REST API

### Struktura projektu:
```
todo-app/
├── node_modules/
├── app.js           (Express API)
├── .env             (Environment variables)
├── .gitignore
├── package.json
├── package-lock.json
└── test/
```

### Funkcjonalność:
- 6 REST endpoints
- CRUD operacje (Create, Read, Update, Delete)
- Express middleware
- Lodash utilities
- Moment date/time
- Dotenv configuration

### Czas: **50 minut** (45 kodowanie + 5 testowanie)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|------|
| 5.1 | [Week5-Day1-2-Lesson5.1.md](Week5-Day1-2-Lesson5.1.md) |
| 5.2 | [Week5-Day3-4-Lesson5.2.md](Week5-Day3-4-Lesson5.2.md) |
| 5.3 | [Week5-Day5-6-Lesson5.3.md](Week5-Day5-6-Lesson5.3.md) |
| 5.4 | [Week5-Day7-Lesson5.4.md](Week5-Day7-Lesson5.4.md) |

---

## ✅ CHECKLIST TYGODNIA 5

### Lekcja 5.1 (npm init):
- [ ] Przeczytałem o package.json
- [ ] Uruchomiłem npm init
- [ ] Uruchomiłem npm init -y
- [ ] Edytowałem package.json ręcznie
- [ ] Zrozumiałem semver (1.2.3)
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 5.2 (Instalacja):
- [ ] Zainstalowałem kilka pakietów
- [ ] Zrozumiałem dependencies
- [ ] Zrozumiałem devDependencies
- [ ] Sprawdziłem node_modules
- [ ] Uruchomiłem npm update
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 5.3 (Scripts):
- [ ] Dodałem skrypty do package.json
- [ ] Uruchamiałem npm start i npm test
- [ ] Uruchamiałem npm run <script>
- [ ] Testowałem Pre/Post hooks
- [ ] Testowałem sekwencyjne i równoległe
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 5.4 (Projekt):
- [ ] Stworzył folder todo-app
- [ ] Zainstalowałem 5 pakietów
- [ ] Stworzył REST API z 6 endpoints
- [ ] Używałem express, lodash, moment
- [ ] Testowałem API (GET, POST, PUT, DELETE)
- [ ] Stworzył .env i .gitignore

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 5 powinieneś umieć:

✅ **npm init:**
- Tworzyć nowe projekty
- Konfigurować package.json
- Rozumieć semver (1.0.0)

✅ **npm install:**
- Instalować production packages
- Instalować dev packages
- Rozróżniać dependencies

✅ **npm scripts:**
- Definiować automatyczne zadania
- Uruchamiać skrypty
- Łączyć wiele skryptów

✅ **Praktyka:**
- Pełny workflow npm
- REST API z Express
- Zarządzanie pakietami

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "npm init asks too many questions"

```bash
# ❌ BŁĄD - Wszystkie pytania
npm init
# Odpowiadaj na każde pytanie

# ✅ DOBRZE - Szybko
npm init -y
```

### "Cannot find module 'express'"

```bash
# ❌ BŁĄD - Zapomnij instalacji
npm start
// Error: Cannot find module 'express'

# ✅ DOBRZE
npm install express
npm start
```

### "node_modules bardzo duży"

```bash
# ❌ NIGDY
git add node_modules/

# ✅ DOBRZE
echo "node_modules/" > .gitignore
git add package.json package-lock.json
```

### "Brakuje npm scripts"

```json
// ❌ BŁĄD
"scripts": {
  "test": "echo \"Error: no test specified\""
}

// ✅ DOBRZE
"scripts": {
  "start": "node index.js",
  "dev": "nodemon index.js",
  "test": "mocha test/**/*.js"
}
```

### "npm run dev nie działa"

```bash
# ❌ BŁĄD - nodemon nie zainstalowany
npm run dev
// Error: nodemon not found

# ✅ DOBRZE
npm install -D nodemon
npm run dev
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- npmjs.com - npm official
- docs.npmjs.com - npm documentation
- semver.org - Semantic Versioning
- github.com/npm/npm - npm repository

### Tutoriale:
- [YouTube] npm for Beginners
- [Article] Understanding npm package.json
- [Docs] npm-scripts documentation
- [Guide] npm install complete guide

### Praktyka:
- Stwórz 5 różnych projektów z npm
- Zainstaluj 20+ popularnych pakietów
- Stwórz własne npm scripts
- Opublikuj testowy pakiet (npm publish)

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 5:

**Tydzień 6 czeka!**
- Lekcja 6.1: Wersjonowanie i lock files
- Lekcja 6.2: Środowisko i konfiguracja
- Lekcja 6.3: Publikowanie pakietów
- Lekcja 6.4: Sesja praktyczna

### Przygotowanie:
1. Odśwież wiedzę o package.json
2. Przydatne: `.npmrc` plik
3. Zaplanuj publikację testowego pakietu

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **npm init -y jest szybki** - dla projektów eksperymentalnych
2. **Zawsze commit package.json i lock file** - nie node_modules
3. **devDependencies dla testów** - rozdziel dev i prod
4. **npm scripts automatyzują wszystko** - start, test, build
5. **npm outdated pokazuje co update'ować** - uruchamiaj regularnie
6. **node_modules do .gitignore** - zawsze!
7. **npm ci do produkcji** - nie npm install

---

## 🎉 PODSUMOWANIE

**Tydzień 5 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 12+ ćwiczeń praktycznych
- ✅ Rest API z 6 endpoints
- ✅ ~2.5 godziny nauki
- ✅ NPM OPANOWANY!

Czego się nauczyłeś:
- ✅ npm init (tworzenie projektów)
- ✅ npm install (zarządzanie pakietami)
- ✅ npm scripts (automatyzacja)
- ✅ Praktyka (pełny workflow)

**Jesteś gotowy na Tydzień 6 (Zaawansowane NPM)!**

---

**Data:** Tydzień 5 z 20 (25%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 6.1 - Wersjonowanie

🚀 **Powodzenia na Tygodniu 6!** 🚀

---

## 📊 POPULARNE PAKIETY DO ZAPAMIĘTANIA

| Pakiet | Zastosowanie | Komenda |
|--------|--------------|---------|
| express | Web framework | npm i express |
| axios | HTTP client | npm i axios |
| lodash | Utilities | npm i lodash |
| moment | Date/time | npm i moment |
| dotenv | Env variables | npm i dotenv |
| mongoose | MongoDB ORM | npm i mongoose |
| nodemon | Auto-restart | npm i -D nodemon |
| mocha | Testing | npm i -D mocha |
| jest | Testing | npm i -D jest |
| webpack | Bundler | npm i -D webpack |

---

## 🔗 PROGRESJA NAUKI

```
Tydzień 1: Fundamenty ✅
Tydzień 2: Moduły ✅
Tydzień 3: Promises ✅
Tydzień 4: Async/Await ✅
Tydzień 5: NPM ✅
    ↓
Tydzień 6: Zaawansowane NPM ← NASTĘPNIE
Tydzień 7-8: Express.js
Tydzień 9-10: MongoDB
Tygodnie 11-20: Zaawansowane
```

---

**Gratulacje! Opanowałeś NPM!** 🎉