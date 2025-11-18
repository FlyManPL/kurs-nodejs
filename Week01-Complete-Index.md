# 📚 TYDZIEŃ 1: KOMPLETNY PRZEWODNIK - WSZYSTKIE LEKCJE

## 🎯 PLAN NA TYDZIEŃ

| Dzień | Lekcja | Temat | Czas | Typ |
|-------|--------|-------|------|-----|
| 1 | 1.1 | Czym jest Node.js? | 30-40 min | Teoria |
| 2-3 | 1.2 | Instalacja i first steps | 45 min | Praktyka |
| 4-5 | 1.3 | Moduły CommonJS | 45 min | Praktyka |
| 6-7 | 1.4 | Projekt - Manager zadań | 60 min | Projekt |
| **RAZEM** | | | **~3-4 godziny** | |

---

## 📖 LEKCJA 1.1: Czym jest Node.js?

**Dokumenty:** [Week1-Day1-Lesson1.1.md](Week1-Day1-Lesson1.1.md)

### Co będziesz robić:
1. Zrozumieć historię Node.js
2. Poznać architekturę (V8, libuv, Event Loop)
3. Nauczyć się głównych zastosowań
4. Porównać przeglądarkę z Node.js

### Główne koncepty:
- Node.js ≠ JavaScript (to runtime)
- V8 Engine kompiluje JavaScript
- Event Loop obsługuje asynchroniczność
- Node.js idealny do API, real-time, CLI tools

### Ćwiczenia:
- Narysuj architekturę na papierze
- Utwórz diagram Event Loop
- Wymień 3 zastosowania Node.js

### Czas: **30-40 minut**

---

## 🖥️ LEKCJA 1.2: Instalacja i First Steps

**Dokumenty:** [Week1-Day2-3-Lesson1.2.md](Week1-Day2-3-Lesson1.2.md)

### Co będziesz robić:
1. Zainstalować Node.js na Windows 11
2. Sprawdzić wersje (node -v, npm -v)
3. Używać REPL
4. Napisać pierwszy program

### Programy do stworzenia:
```
hello.js              → Hello World
math.js              → Operacje matematyczne
loop.js              → Pętle i tablice
```

### Kroki instalacji:
1. Pobierz LTS z nodejs.org
2. Uruchom instalator
3. Zaznacz "Add to PATH"
4. Zrestartuj komputer
5. Sprawdź: `node --version`

### REPL zabawy:
```javascript
> 2 + 2
4
> const name = 'Alice'
> console.log(`Cześć, ${name}!`)
Cześć, Alice!
```

### Czas: **45 minut** (30 instalacja + 15 praktyka)

---

## 📦 LEKCJA 1.3: Moduły CommonJS

**Dokumenty:** [Week1-Day4-5-Lesson1.3.md](Week1-Day4-5-Lesson1.3.md)

### Co będziesz robić:
1. Tworzyć własne moduły
2. Eksportować z `module.exports`
3. Importować z `require()`
4. Organizować kod w pliki

### Struktura projektu:
```
calculator-project/
├── app.js           (główny)
├── math.js          (moduł matematyczny)
└── formatter.js     (moduł formatujący)
```

### Kluczowe pojęcia:
- **module.exports** = co eksportujesz
- **require()** = jak importujesz
- **CommonJS** = system Node.js (inny niż przeglądarka)

### Projekt: Kalkulator
```javascript
const math = require('./math.js');
const result = math.add(5, 3);  // 8
```

### Czas: **45 minut** (10 teoria + 35 praktyka)

---

## 🚀 LEKCJA 1.4: Projekt - Manager Zadań

**Dokumenty:** [Week1-Day6-7-Lesson1.4.md](Week1-Day6-7-Lesson1.4.md)

### Co będziesz robić:
1. Budować większy projekt z wieloma modułami
2. Pracować z plikami JSON
3. Organizować strukturę folderów
4. Integrować wszystkie komponenty

### Struktura projektu:
```
todo-project/
├── app.js
├── managers/
│   └── tasksManager.js
├── utils/
│   ├── validator.js
│   └── formatter.js
└── data/
    └── tasks.json
```

### Moduły do stworzenia:
1. **validator.js** - sprawdzanie danych
2. **formatter.js** - formatowanie wyników
3. **tasksManager.js** - logika biznesowa
4. **app.js** - główny plik

### Funkcjonalność:
- ✅ Dodawanie zadań
- ✅ Oznaczanie jako wykonane
- ✅ Usuwanie zadań
- ✅ Wyszukiwanie
- ✅ Statystyki
- ✅ Zapis do JSON

### Czas: **60 minut** (40 kodowanie + 20 testowanie)

---

## 📋 PLIKI DO POBRANIA

Wszystkie 4 lekcje są dostępne jako osobne dokumenty:

| Lekcja | Plik |
|--------|------|
| 1.1 | [Week1-Day1-Lesson1.1.md](Week1-Day1-Lesson1.1.md) |
| 1.2 | [Week1-Day2-3-Lesson1.2.md](Week1-Day2-3-Lesson1.2.md) |
| 1.3 | [Week1-Day4-5-Lesson1.3.md](Week1-Day4-5-Lesson1.3.md) |
| 1.4 | [Week1-Day6-7-Lesson1.4.md](Week1-Day6-7-Lesson1.4.md) |

---

## ✅ CHECKLIST TYGODNIA 1

### Lekcja 1.1:
- [ ] Przeczytałem o architekturze Node.js
- [ ] Zrozumiałem Event Loop
- [ ] Wymieniłem 3 zastosowania Node.js
- [ ] Narysowałem diagram na papierze

### Lekcja 1.2:
- [ ] Zainstalowałem Node.js
- [ ] Sprawdziłem: `node -v` i `npm -v`
- [ ] Otworzyłem REPL i eksperymentowałem
- [ ] Stworzył program hello.js i uruchomiłem go

### Lekcja 1.3:
- [ ] Stworzyłem plik math.js
- [ ] Stworzyłem plik formatter.js
- [ ] Zintegrowałem moduły w app.js
- [ ] Uruchomiłem kalkulator bez błędów

### Lekcja 1.4:
- [ ] Stworzył strukturę folderów (managers, utils, data)
- [ ] Stworzył validator.js
- [ ] Stworzył formatter.js
- [ ] Stworzył tasksManager.js
- [ ] Stworzył app.js z testami
- [ ] Uruchomiłem projekt bez błędów
- [ ] Sprawdziłem plik data/tasks.json

---

## 🎓 CO NAUCZYŁEŚ SIĘ

Po Tygodniu 1 powinieneś umieć:

✅ **Technika:**
- Zainstalować Node.js
- Używać REPL
- Pisać proste programy
- Tworzyć moduły
- Pracować z JSON

✅ **Koncepcje:**
- Rozumieć Event Loop
- Znać architekturę Node.js
- Wyjaśnić CommonJS
- Organizować kod w moduły

✅ **Praktyka:**
- Napisać 5+ programów
- Stworzył 3 projekty (Hello, Kalkulator, Manager)
- Debugować błędy
- Czytać dokumentację

---

## 🔥 NAJCZĘSTSZE BŁĘDY - ROZWIĄZANIA

### "node is not recognized"
```bash
# Rozwiązanie:
1. Odinstaluj Node.js
2. Zainstaluj ponownie
3. Zaznacz "Add to PATH"
4. Zrestartuj komputer
```

### "Cannot find module"
```bash
# Sprawdzaj:
1. Czy plik istnieje?
2. Czy używasz ./ lub ../
3. Czy jesteś w dobrym folderze?
4. Czy rozszerzenie to .js?
```

### Błędy w kodzie (syntax errors)
```javascript
// SPRAWDZAJ:
- Cudzysłowy: "string" lub 'string' (nie bez nich!)
- Średniki: ; (czasem wymagane)
- Nawiasy: ( ) [ ] { } (muszą być sparowane)
- Nazwy funkcji: console.log (nie consol.log!)
```

### JSON nie zapisuje się
```javascript
// PAMIĘTAJ:
1. Wywoływać saveTasks() po każdej zmianie
2. Sprawdzać czy katalog istnieje
3. Używać path.join() zamiast stringów
```

---

## 📚 DODATKOWE ZASOBY

### Oficjalna dokumentacja:
- nodejs.org - oficjalna strona
- nodejs.org/en/docs/ - dokumentacja API

### Tutoriale:
- [YouTube] Traversy Media - Node.js Tutorial
- [YouTube] CodeWithMosh - The Complete Node.js Course

### Praktyka:
- GitHub - szukaj "nodejs beginner projects"
- LeetCode - JavaScript wyzwania

---

## 🎯 NASTĘPNE KROKI

Po ukończeniu Tygodnia 1:

**Tydzień 2 czeka na Ciebie!**
- Lekcja 2.1: Moduł FS (File System)
- Lekcja 2.2: Moduł Path i OS
- Lekcja 2.3: Moduł HTTP i Events
- Lekcja 2.4: Sesja praktyczna

### Przygotowanie:
1. Poznaj tematy Tygodnia 2 na dokumencie planu
2. Przygotuj folder dla nowych projektów
3. Zainstaluj VSCode (jeśli jeszcze go nie masz)
4. Przeczytaj rekomendacje na następną lekcję

---

## 💡 PORADY NA PRZYSZŁOŚĆ

1. **Nie przeskakuj lekcji** - każda buduje na poprzedniej
2. **Pisz kod ręcznie** - nie copy-paste wszystko
3. **Eksperymentuj** - zmienia wartości, obserwuj co się dzieje
4. **Czytaj błędy** - wskazują dokładnie co jest nie tak
5. **Rób notatki** - zapisuj co nauczyłeś się
6. **Debuguj** - dodawaj console.log() wszędzie
7. **Prosi o pomoc** - Stack Overflow, Reddit r/learnprogramming

---

## 🎉 PODSUMOWANIE

**Tydzień 1 - UKOŃCZONY!**

Zrobił:
- ✅ 4 lekcje
- ✅ 3 projekty
- ✅ ~4 godzin nauki
- ✅ Fundamenty Node.js

Czego się nauczyłeś:
- ✅ Architekturę Node.js
- ✅ Instalację i REPL
- ✅ Moduły CommonJS
- ✅ Strukturę projektu
- ✅ Pracę z JSON

**Jesteś gotowy na Tydzień 2!**

---

**Data:** Tydzień 1 z 20 (5%)
**Status:** ✅ UKOŃCZONE
**Następna lekcja:** Lekcja 2.1 - Moduł FS

🚀 **Powodzenia na Tygodniu 2!** 🚀