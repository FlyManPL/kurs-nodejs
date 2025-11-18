# 📚 TYDZIEŃ 6: KOMPLETNY PRZEWODNIK - ZAAWANSOWANE NPM

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1-2 | 6.1 | Wersjonowanie i lock files | 40 min | Teoria + Praktyka |
| 3-4 | 6.2 | Środowisko i konfiguracja | 45 min | Praktyka |
| 5-6 | 6.3 | Publikowanie pakietów | 50 min | Praktyka |
| 7 | 6.4 | Sesja praktyczna | 55 min | Projekt |
| **RAZEM** | | | **~3 godziny** | |

---

## 📖 LEKCJA 6.1: Wersjonowanie i lock files

**Dokumenty:** [Week6-Day1-2-Lesson6.1.md](Week6-Day1-2-Lesson6.1.md)

### Co będziesz robić:
1. Pracować z `package-lock.json`
2. Rozróżniać `npm install` i `npm ci`
3. Zarządzać wersjami w zespołach
4. Gwarantować reprodukowalność budów
5. Pracować z Git i lock files

### Główne koncepty:
- package-lock.json - blokuje dokładne wersje
- npm ci - instalacja w produkcji
- npm install - instalacja w developmentu
- Scenario zespołowy
- Git workflow z lock file

### Projekty/Ćwiczenia:
- Przygotowanie lock file
- Scenariusz zespołowy
- Update wersji
- Git workflow
- 3 ćwiczenia

### Czas: **40 minut** (10 teoria + 30 praktyka)

---

## 🔧 LEKCJA 6.2: Środowisko i konfiguracja

**Dokumenty:** [Week6-Day3-4-Lesson6.2.md](Week6-Day3-4-Lesson6.2.md)

### Co będziesz robić:
1. Konfigurować `.npmrc`
2. Pracować z registrami (registry)
3. Zarządzać private packages
4. Ustawiać autentykację
5. Konfigurować scopes

### Główne koncepty:
- .npmrc - konfiguracja npm
- Registry - publiczne i private
- Scoped packages (@scope/package)
- Auth tokens - bezpieczna autentykacja
- Proxy i SSL

### Projekty/Ćwiczenia:
- Tworzenie .npmrc
- Login i logout
- Registry configuration
- Private packages
- 3 ćwiczenia

### Czas: **45 minut** (10 teoria + 35 praktyka)

---

## 📦 LEKCJA 6.3: Publikowanie pakietów

**Dokumenty:** [Week6-Day5-6-Lesson6.3.md](Week6-Day5-6-Lesson6.3.md)

### Co będziesz robić:
1. Przygotować pakiet do publikacji
2. Opublikować na npm
3. Zarządzać wersjami
4. Pisać dokumentację
5. Pracować z licencjami

### Główne koncepty:
- Struktura pakietu (src/, test/, README)
- package.json dla publikacji
- LICENSE - MIT, Apache, GPL
- README.md - dokumentacja
- npm publish i npm version

### Projekty/Ćwiczenia:
- String Utilities Package
- Kompletna dokumentacja
- MIT licencja
- Publikacja na npm
- 3 ćwiczenia

### Czas: **50 minut** (15 teoria + 35 praktyka)

---

## 💎 LEKCJA 6.4: Sesja praktyczna

**Dokumenty:** [Week6-Day7-Lesson6.4.md](Week6-Day7-Lesson6.4.md)

### Co będziesz robić:
1. Pracować z lock files w zespołach
2. Konfigurować .npmrc i registry
3. Publikować własne pakiety
4. Zarządzać wersjami
5. Opublikować professional pakiet

### Struktura projektu:
```
math-utils/
├── src/
│   └── index.js          (10 funkcji)
├── test/
│   └── test.js           (Testy)
├── package.json          (Complete)
├── README.md             (Dokumentacja)
├── LICENSE               (MIT)
└── .npmignore
```

### Funkcjonalność:
- 10 math functions (add, subtract, multiply...)
- Complete tests (9+ testów)
- Professional README
- MIT License
- Semantic versioning

### Czas: **55 minut** (50 kodowanie + 5 publikacja)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje + indeks:

| Lekcja | Link |
|--------|------|
| 6.1 | [Week6-Day1-2-Lesson6.1.md](Week6-Day1-2-Lesson6.1.md) |
| 6.2 | [Week6-Day3-4-Lesson6.2.md](Week6-Day3-4-Lesson6.2.md) |
| 6.3 | [Week6-Day5-6-Lesson6.3.md](Week6-Day5-6-Lesson6.3.md) |
| 6.4 | [Week6-Day7-Lesson6.4.md](Week6-Day7-Lesson6.4.md) |

---

## ✅ CHECKLIST TYGODNIA 6

### Lekcja 6.1 (Lock files):
- [ ] Przeczytałem o package-lock.json
- [ ] Zrozumiałem npm ci vs npm install
- [ ] Praktykował scenario zespołowy
- [ ] Commitowałem lock file
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 6.2 (Konfiguracja):
- [ ] Stworzył .npmrc
- [ ] Zalogowałem się do npm
- [ ] Konfigurował registry
- [ ] Testowałem scoped packages
- [ ] Zrobiłem 3 ćwiczenia

### Lekcja 6.3 (Publikowanie):
- [ ] Stworzył struktura pakietu
- [ ] Napisał kod z dokumentacją
- [ ] Stworzył README.md
- [ ] Stworzył LICENSE
- [ ] Opublikował na npm (lub testowo)

### Lekcja 6.4 (Projekt):
- [ ] Stworzył math-utils pakiet
- [ ] Napisał 10 funkcji
- [ ] Dodał testy (wszystkie passują)
- [ ] Stworzył professionalne README
- [ ] Opublikował na npm

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 6 powinieneś umieć:

✅ **Lock Files:**
- Rozumieć package-lock.json
- Używać npm ci w produkcji
- Pracować w zespołach bez konfliktów

✅ **Konfiguracja:**
- Tworzyć .npmrc
- Zarządzać registry
- Autentykować się bezpiecznie

✅ **Publikowanie:**
- Przygotować pakiet do publikacji
- Opublikować na npm
- Zarządzać wersjami (semver)

✅ **Praktyka:**
- Pełny workflow npm
- Professional pakiet
- Testowanie i dokumentacja

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "Zawsze npm ci lub npm install?"

```bash
# Development
npm install              # OK, mogą zainstalować się nowe wersje

# Production / CI/CD
npm ci                   # ZAWSZE! Dokładne wersje
```

### "Publikuję pakiet, ale nikt go nie widzi"

```bash
# ❌ BŁĄD - Nie zalogowany
npm publish

# ✅ DOBRZE
npm login
npm whoami
npm publish
```

### "Lock file ma konflikty w Git"

```bash
# Rozwiąż konflikt:
npm install
git add package-lock.json
git commit -m "Resolve lock file conflict"
```

### "Moja konfiguracja .npmrc nie działa"

```bash
# Sprawdź priorytet:
npm config list

# Czyszczenie:
npm config delete <key>

# Verify:
npm config get <key>
```

### ".npmrc w Git z auth tokenem!"

```bash
# ❌ NIGDY commituj auth token!
# ✅ Użyj environment variables

# .npmrc
//registry.npmjs.org/:_authToken=${NPM_TOKEN}

# export
export NPM_TOKEN=npm_xxxxx
```

---

## 📚 DODATKOWE ZASOBY

### Dokumentacja:
- docs.npmjs.com - Official npm docs
- npmjs.com - Package registry
- semver.org - Semantic Versioning
- github.com/npm/npm - npm source

### Tutoriale:
- [Docs] npm ci vs install
- [Docs] .npmrc configuration
- [YouTube] Publishing npm packages
- [Article] npm best practices

### Praktyka:
- Publikuj 3+ własne pakiety
- Pracuj z private registrami
- Eksperimentuj z scoped packages
- Utrzymuj istniejące pakiety

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 6:

**Tydzień 7 czeka!**
- Lekcja 7.1: Podstawy Express.js
- Lekcja 7.2: Routing i parametry
- Lekcja 7.3: Response handling
- Lekcja 7.4: Sesja praktyczna

### Przygotowanie:
1. Odśwież wiedzę o npm
2. Przydatne: Postman (testowanie API)
3. Zaplanuj Express aplikację

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Zawsze commit lock file** - Gwarancja reprodukowalności
2. **npm ci w CI/CD** - Nie npm install!
3. **Versioning jest ważne** - Przestrzegaj semver
4. **Dokumentacja to klucz** - README musi być dobry
5. **Testy przed publikacją** - prepublishOnly script
6. **Auth token w env** - Nigdy nie w Git
7. **License jasno określona** - MIT, Apache, GPL

---

## 🎉 PODSUMOWANIE

**Tydzień 6 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 12+ ćwiczeń
- ✅ 2+ publicznych pakietów
- ✅ ~3 godziny nauki
- ✅ ZAAWANSOWANE NPM OPANOWANE!

Czego się nauczyłeś:
- ✅ Lock files (reprodukowalność)
- ✅ Konfiguracja (registry, auth)
- ✅ Publikowanie (professional pakiety)
- ✅ Praktyka (pełny workflow)

**Jesteś gotowy na Tydzień 7 (Express.js)!**

---

**Data:** Tydzień 6 z 20 (30%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 7.1 - Express.js Basics

🚀 **Powodzenia na Tygodniu 7!** 🚀

---

## 📊 NARZĘDZIA Z TYGODNIA 6

| Narzędzie | Zastosowanie |
|-----------|--------------|
| package-lock.json | Blokowanie wersji pakietów |
| npm ci | Clean install (produkcja) |
| .npmrc | Konfiguracja npm |
| npm publish | Publikowanie pakietów |
| npm version | Bump wersji (patch/minor/major) |
| npm login/logout | Autentykacja |
| npm registry | Publiczne/private repozytoria |
| npm whoami | Sprawdzenie użytkownika |

---

## 🔗 PROGRESJA NAUKI

```
Tydzień 1: Fundamenty ✅
Tydzień 2: Moduły ✅
Tydzień 3: Promises ✅
Tydzień 4: Async/Await ✅
Tydzień 5: NPM Basics ✅
Tydzień 6: NPM Advanced ✅
    ↓
Tydzień 7-8: Express.js ← NASTĘPNIE
Tydzień 9-10: MongoDB
Tydzień 11-12: Autoryzacja
Tygodnie 13-20: Zaawansowane
```

---

**Gratulacje! Opanowałeś zaawansowane NPM!** 🎉