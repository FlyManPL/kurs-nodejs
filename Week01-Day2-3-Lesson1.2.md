# TYDZIEŃ 1 - DZIEŃ 2-3: Instalacja i First Steps

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Zainstalować Node.js na Windows 11
- Weryfikować poprawną instalację
- Używać REPL (Read-Eval-Print Loop)
- Uruchomić swój pierwszy program "Hello World"
- Pracować z npm

## 2. CZAS POTRZEBNY

**45 minut** (30 min instalacja + 15 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Windows 11 z dostępem do internetu
- Administrator (czasami wymagany)
- VSCode (polecony) lub dowolny edytor
- Przeglądarka Chrome/Edge/Firefox

## 4. KONCEPCJE DO NAUKI

### 4.1 Czym jest npm?

npm = **Node Package Manager** = Menedżer pakietów

```
npm to repozytorium (biblioteka) zawierające
miliony pakietów (bibliotek) do Node.js.

Instaluje się razem z Node.js!
```

**Analogia:**
- App Store → aplikacje na iPhone
- Play Store → aplikacje na Android
- npm → biblioteki dla Node.js

### 4.2 Czym jest REPL?

REPL = **Read-Eval-Print Loop** = Pętla odczyt-oblicz-wydrukuj

```
┌──────────────────────────────────┐
│  Wpisz kod                        │
└──────────────┬───────────────────┘
               │ (Read)
┌──────────────▼───────────────────┐
│  Node.js interpretuje kod         │
└──────────────┬───────────────────┘
               │ (Eval)
┌──────────────▼───────────────────┐
│  Wyświetla wynik                 │
└──────────────┬───────────────────┘
               │ (Print)
┌──────────────▼───────────────────┐
│  Czeka na następny wkład (Loop)  │
└──────────────────────────────────┘
```

**Porównanie:**
- Python REPL: `python` → `>>>`
- Node.js REPL: `node` → `>`
- JavaScript w przeglądarce: F12 Console

### 4.3 Wersje Node.js

| Wersja | Typ | Użycie |
|--------|-----|--------|
| LTS | Long-Term Support | Produkcja |
| Current | Najnowsza | Development |

**LTS** = Stabilne, wsparcie przez lata (np. 20.x, 18.x)  
**Current** = Nowe features, eksperymentalne

Dla początkujących: **zawsze pobierz LTS**

## 5. KROK PO KROKU

### CZĘŚĆ A: INSTALACJA NODE.JS

#### Krok 1: Otwórz przeglądarkę

Przejdź do: **https://nodejs.org**

#### Krok 2: Pobierz instalator

Zobaczysz dwie duże przyciski:

```
┌──────────────────────┐    ┌──────────────────────┐
│ LTS                  │    │ Current              │
│ (Rekomendowane)      │    │ (Najnowsze)          │
│ v20.x.x              │    │ v21.x.x              │
│ ← KLIKNIJ TEN        │    │                      │
└──────────────────────┘    └──────────────────────┘
```

Pobierz **LTS** (lewy przycisk)

**Uwaga**: Sprawdź czy pobiera się `.msi` (nie `.zip`)

#### Krok 3: Uruchom instalator

Znaleziony plik: `node-v20.x.x-x64.msi`

1. Kliknij dwa razy
2. Pojawi się okno "Node.js Setup"

#### Krok 4: Kreator instalacji

Następuj kroki (kliknij **Next >** na każdym ekranie):

**Ekran 1: Welcome**
```
Witaj w instalatorze Node.js
[I accept the terms in the License Agreement] ✓
```
→ Kliknij: **Next >**

**Ekran 2: Destination Folder**
```
Where should Node.js be installed?
Folder: C:\Program Files\nodejs
```
→ Nie zmieniaj, kliknij: **Next >**

**Ekran 3: Custom Setup**
```
Zaznacz te opcje:
☑ Node.js runtime
☑ npm package manager
☑ Add to PATH ← WAŻNE!
```
→ Kliknij: **Next >**

**Ekran 4: Tools for Native Modules**
```
Opcjonalne, możesz pominąć
```
→ Kliknij: **Next >**

**Ekran 5: Ready to Install**
```
Wszystko ustawione, gotowy do instalacji?
```
→ Kliknij: **Install**

Czekaj... (1-3 minuty)

**Ekran 6: Successfully Installed**
```
Instalacja zakończona!
```
→ Kliknij: **Finish**

#### Krok 5: Zrestartuj komputer

**WAŻNE**: Zrestartuj Windows po instalacji!

Powód: Zmienne PATH wymagają restartowania.

### CZĘŚĆ B: WERYFIKACJA INSTALACJI

#### Krok 1: Otwórz Command Prompt

**Metoda 1:**
- Naciśnij: **Win + R**
- Wpisz: `cmd`
- Naciśnij: **Enter**

**Metoda 2:**
- Kliknij Start
- Wpisz: `cmd`
- Kliknij Command Prompt

#### Krok 2: Sprawdź wersje

```bash
node --version
```

Powinieneś zobaczyć coś w rodzaju:
```
v20.11.0
```

Jeśli nie widzisz - wędruj do kroku 5 CZĘŚĆ A.

```bash
npm --version
```

Powinieneś zobaczyć:
```
9.8.1
```

✅ Jeśli oba polecenia działają → **SUPER! Node.js zainstalowany!**

## 6. KOD DO SKOPIOWANIA

### Program 1: Hello World (najprostszy)

**Krok 1:** Utwórz plik

Na pulpicie lub w folderze utwórz plik: `hello.js`

**Krok 2:** Wpisz kod

```javascript
console.log('Hello, Node.js!');
console.log('Moja pierwsza aplikacja');
```

**Krok 3:** Uruchom w Command Prompt

```bash
node hello.js
```

**Oczekiwany output:**
```
Hello, Node.js!
Moja pierwsza aplikacja
```

### Program 2: REPL - Interaktywnie

**Krok 1:** Otwórz REPL

```bash
node
```

Zobaczysz:
```
>
```

(przycisk `>` to prompt REPL)

**Krok 2:** Eksperymentuj

```javascript
> console.log('Hello!')
Hello!
undefined

> 2 + 2
4

> const name = 'Alice'
> console.log(`Cześć, ${name}!`)
Cześć, Alice!
undefined

> [1, 2, 3].map(x => x * 2)
[ 2, 4, 6 ]

> Math.sqrt(16)
4
```

**Krok 3:** Wyjdź z REPL

Naciśnij: **Ctrl + D** lub wpisz:

```javascript
> .exit
```

### Program 3: Operacje Matematyczne

**Plik:** `math.js`

```javascript
// Zmienne
const x = 10;
const y = 5;

// Operacje
console.log(`${x} + ${y} = ${x + y}`);
console.log(`${x} - ${y} = ${x - y}`);
console.log(`${x} * ${y} = ${x * y}`);
console.log(`${x} / ${y} = ${x / y}`);
console.log(`${x} % ${y} = ${x % y}`);
console.log(`${x} ** ${y} = ${x ** y}`);

// Zaokrąglenie
console.log('Math.floor(3.7) =', Math.floor(3.7));
console.log('Math.ceil(3.2) =', Math.ceil(3.2));
console.log('Math.round(3.5) =', Math.round(3.5));

// Pierwiastek
console.log('Math.sqrt(25) =', Math.sqrt(25));
```

**Uruchomienie:**
```bash
node math.js
```

**Output:**
```
10 + 5 = 15
10 - 5 = 5
10 * 5 = 50
10 / 5 = 2
10 % 5 = 0
10 ** 5 = 100000
Math.floor(3.7) = 3
Math.ceil(3.2) = 4
Math.round(3.5) = 4
Math.sqrt(25) = 5
```

### Program 4: Pętla i Tablice

**Plik:** `loop.js`

```javascript
// Pętla for
console.log('=== Pętla FOR ===');
for (let i = 1; i <= 5; i++) {
  console.log(`Iteracja ${i}`);
}

// Tablica
console.log('\n=== TABLICA ===');
const liczby = [1, 2, 3, 4, 5];
console.log('Liczby:', liczby);
console.log('Pierwszy element:', liczby[0]);
console.log('Ostatni element:', liczby[liczby.length - 1]);

// Pętla po tablicy
console.log('\n=== Pętla po tablicy ===');
for (const num of liczby) {
  console.log(`* ${num}`);
}

// Map - transformacja
console.log('\n=== MAP (transformacja) ===');
const podwojone = liczby.map(x => x * 2);
console.log('Podwojone:', podwojone);

// Filter - filtrowanie
console.log('\n=== FILTER (filtrowanie) ===');
const parzyste = liczby.filter(x => x % 2 === 0);
console.log('Liczby parzyste:', parzyste);
```

**Uruchomienie:**
```bash
node loop.js
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Sprawdź wersje

W Command Prompt wykonaj:
```bash
node --version
npm --version
node --help
```

Zapisz wersje w pliku tekstowym.

### Ćwiczenie 2: REPL Eksperymenty

W REPL:
```javascript
> const imie = 'Twoje imię'
> const rok_urodzenia = 2000
> const wiek = 2024 - rok_urodzenia
> console.log(`${imie} ma ${wiek} lat`)
```

### Ćwiczenie 3: Kalkulator Prosty

Utwórz plik `kalkulator.js`:

```javascript
const liczba1 = 20;
const liczba2 = 8;

console.log('=== KALKULATOR ===');
console.log(`Liczba 1: ${liczba1}`);
console.log(`Liczba 2: ${liczba2}`);
console.log(`Suma: ${liczba1 + liczba2}`);
console.log(`Różnica: ${liczba1 - liczba2}`);
console.log(`Iloczyn: ${liczba1 * liczba2}`);
console.log(`Iloraz: ${(liczba1 / liczba2).toFixed(2)}`);
```

Uruchom: `node kalkulator.js`

### Ćwiczenie 4: Lista Rzeczy

Utwórz plik `lista.js`:

```javascript
const lista = ['chleb', 'mleko', 'jabłka', 'masło'];

console.log('=== LISTA ZAKUPÓW ===');
lista.forEach((przedmiot, indeks) => {
  console.log(`${indeks + 1}. ${przedmiot}`);
});

console.log(`\nRazem przedmiotów: ${lista.length}`);
```

Uruchom: `node lista.js`

## 8. CZĘSTE BŁĘDY

### Błąd 1: "node is not recognized"

```
'node' is not recognized as an internal or external command
```

**Przyczyna:** Nie zaznaczył "Add to PATH" w instalacji

**Rozwiązanie:**
- Odinstaluj Node.js
- Zainstaluj znów i zaznacz "Add to PATH"
- Zrestartuj komputer

### Błąd 2: Błędy w kodzie

```javascript
// ❌ BŁĄD
consol.log('Hello')  // consol zamiast console

// ✅ DOBRZE
console.log('Hello')
```

### Błąd 3: Brakujący cudzysłów

```javascript
// ❌ BŁĄD
console.log(Hello)  // Hello bez cudzysłowów

// ✅ DOBRZE
console.log('Hello')
```

### Błąd 4: Złe znaki

```javascript
// ❌ BŁĄD
console.log("test")  // "" zamiast ''

// ✅ DOBRZE (oba działają)
console.log('test')
console.log("test")
```

### Błąd 5: "Cannot find module"

```
Error: Cannot find module './plik'
```

**Przyczyna:** Plik jest w innym folderze

**Rozwiązanie:** Upewnij się, że uruchamiasz z prawidłowego folderu

```bash
# Sprawdź gdzie jesteś
cd
pwd

# Przejdź do prawidłowego folderu
cd Desktop
node program.js
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Zainstalowałeś Node.js na Windows 11  
✅ Zweryfikowałeś poprawną instalację  
✅ Uruchomiłeś REPL  
✅ Stworzył program "Hello World"  
✅ Pracowałeś z konsola (console.log)  
✅ Znasz podstawowe operacje i tablice  
✅ Potrafisz uruchamiać programy z Command Prompt  

## 10. NASTĘPNA LEKCJA

**Lekcja 1.3: Wprowadzenie do modułów**
- Nauczysz się tworzyć własne moduły
- Zrozumiesz require() i module.exports
- Stworzysz pierwszy moduł matematyczny

---

**Godzina**: 45 min  
**Typ**: Praktyczna + instalacja  
**Następna lekcja**: Jutro lub za kilka dni