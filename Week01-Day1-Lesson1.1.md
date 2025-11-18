# TYDZIEŃ 1 - DZIEŃ 1: Czym jest Node.js?

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz rozumieć:
- Jak Node.js działa i czym się różni od przeglądarki
- Architekturę Node.js (V8, libuv, Event Loop)
- Główne zastosowania Node.js w praktyce
- Dlaczego Node.js jest ważny dla developera

## 2. CZAS POTRZEBNY

**30-40 minut** (czytanie + eksperymenty w REPL)

## 3. WYMAGANE NARZĘDZIA

- Komputer z Windows 11
- Dostęp do internetu
- **Uwaga**: Node.js nie musi być jeszcze zainstalowany - ta lekcja jest teoretyczna
- Edytor tekstu (VSCode, Notepad++) - opcjonalnie
- Przeglądarka internetowa

## 4. KONCEPCJE DO NAUKI

### 4.1 Historia Node.js

Node.js został stworzony w **2009 roku** przez **Ryana Dahla**. Jego celem było umożliwienie pisania serwerów w JavaScripcie.

```
2009 → Ryan Dahl tworzy Node.js
2010 → NPM (Node Package Manager) - zarządzanie pakietami
2015 → Node Foundation - standardyzacja
2021 → Node.js 16 - dojrzałe, stabilne API
2024 → Node.js 20+ LTS - produkcja
```

### 4.2 Architektura Node.js

Node.js to **runtime environment** (środowisko uruchomieniowe) dla JavaScriptu. Składa się z trzech głównych części:

```
┌────────────────────────────────────────┐
│         JAVASCRIPT KOD                  │
│    (Twoja aplikacja Node.js)            │
└─────────────────┬──────────────────────┘
                  │
┌─────────────────▼──────────────────────┐
│       NODE.JS API LAYER                 │
│  (fs, http, path, events itp.)         │
└─────────────────┬──────────────────────┘
                  │
┌─────────────────▼──────────────────────┐
│  V8 ENGINE | libuv | OpenSSL | zlib    │
│  (Silnik JavaScript + biblioteki)      │
└─────────────────┬──────────────────────┘
                  │
┌─────────────────▼──────────────────────┐
│       SYSTEM OPERACYJNY                 │
│    (Windows, Linux, macOS)              │
└────────────────────────────────────────┘
```

#### Komponenty:

**1. V8 Engine** (Google)
- Kompiluje JavaScript do kodu maszynowego
- Bardzo szybki
- To samo co w Chrome

**2. libuv**
- Biblioteka do operacji asynchronicznych
- Obsługuje I/O (czytanie plików, sieć)
- Obsługuje timery (setTimeout, setInterval)
- Event Loop

**3. OpenSSL**
- Bezpieczeństwo i szyfrowanie
- HTTPS, SSL/TLS

**4. zlib**
- Kompresja danych
- Gzip compression

### 4.3 Przeglądarka vs Node.js

| Aspekt | Przeglądarka | Node.js |
|--------|-------------|---------|
| **Środowisko** | Frontend (klient) | Backend (serwer) |
| **Dostęp do DOM** | ✅ Tak | ❌ Nie (nie ma DOM) |
| **Dostęp do systemu plików** | ❌ Nie (bezpieczeństwo) | ✅ Tak (fs moduł) |
| **Global object** | `window` | `global` |
| **Port** | Port przeglądarki | Port serwera (3000, 8080) |
| **Moduły** | ES6 modules (`import`) | CommonJS (`require`) |
| **Użycie** | Interaktywne UI | API, serwery, CLI tools |

### 4.4 Event Loop (Pętla Zdarzeń)

Node.js wykorzystuje **event-driven** model. Pozwala na obsługę wielu operacji równocześnie, mimo że JavaScript jest **single-threaded** (jednakowątkowy).

```
┌─────────────────────────────────────┐
│     Główny wątek (Main Stack)       │
│                                     │
│  Wykonuj kod synchroniczny         │
│  Obsługuj zdarzenia asynchroniczne │
│  Wykonuj callbacki                 │
└──────────────┬──────────────────────┘
               │
        Operacja I/O
        (np. czytanie pliku)
               │
               ▼
┌─────────────────────────────────────┐
│       libuv Event Loop              │
│                                     │
│  Obsługuj operacje w tle            │
│  Czekaj na zdarzenia                │
│  Powróć do głównego wątku            │
└─────────────────────────────────────┘
```

**Fazy Event Loop:**

1. **Timers** - setTimeout, setInterval
2. **Pending I/O** - odłożone operacje I/O
3. **Idle, prepare** - wewnętrzne
4. **Poll** - oczekuj na nowe zdarzenia
5. **Check** - setImmediate
6. **Close** - zamykanie połączeń

### 4.5 Zastosowania Node.js

**1. REST API** (najpopularniejsze)
```javascript
// Server słuchający na porcie 3000
app.get('/users', (req, res) => {
  res.json([{ id: 1, name: 'Alice' }]);
});
```

**2. Real-time aplikacje** (WebSockety)
- Chat aplikacje
- Notyfikacje na żywo
- Współpraca w czasie rzeczywistym

**3. Mikroserwisy**
- Małe, niezależne serwisy
- Łatwe do skalowania

**4. CLI Tools** (narzędzia wiersza poleceń)
- npm, webpack, eslint
- Automacja taskówów

**5. Streaming danych**
- YouTube, Netflix
- Upload/Download plików

**6. IoT** (Internet of Things)
- Raspberry Pi
- Mikrokontrolery

## 5. KROK PO KROKU

### Krok 1: Zrozum model asynchroniczny

Node.js nie czeka na operacje:

```
BLOKUJĄCY KOD (zły):
przeczytaj_plik('data.txt')    ← Program czeka tutaj!
pokaż_wynik()

NON-BLOCKING KOD (dobry):
przeczytaj_plik_asynchronicznie('data.txt', () => {
  pokaż_wynik()
})
pokaż_komunikat('Czytanie w tle...')
```

### Krok 2: Porównaj architekturę

**Tradycyjny serwer (jak Apache):**
```
Każde żądanie → Nowy wątek (ciężkie!)
1000 żądań = 1000 wątków = duża pamięć
```

**Node.js:**
```
Wszystkie żądania → Jeden wątek + Event Loop
1000 żądań = mała pamięć, szybko
```

### Krok 3: Wizualizuj Event Loop

```
START
  │
  ├─→ Wykonaj kod synchroniczny
  │    (console.log, zmienne, itd.)
  │
  ├─→ Zaplanuj asynchroniczne operacje
  │    (fs.readFile, setTimeout, fetch)
  │
  ├─→ LOOP: Czekaj na zdarzenia
  │   ├─ Timer gotowy? → Wykonaj callback
  │   ├─ Plik przeczytany? → Wykonaj callback
  │   ├─ Żądanie sieciowe? → Wykonaj callback
  │   └─ Brak zdarzeń? → Czekaj lub Exit
  │
  └─→ KONIEC
```

## 6. KOD DO SKOPIOWANIA

W tej lekcji nie ma kodu do uruchomienia (jeszcze!). To są tylko koncepcje.

Ale możesz zapisać to w pliku `concepts.md`:

```markdown
# Node.js Concepts

## Architektura
- V8: Kompilator JavaScript
- libuv: Event Loop
- OpenSSL: Bezpieczeństwo
- zlib: Kompresja

## Event Loop Fazy
1. Timers
2. Pending I/O
3. Idle, prepare
4. Poll
5. Check
6. Close

## Zastosowania
- REST APIs
- Real-time apps (WebSockets)
- CLI tools
- Microservices
- IoT applications
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Porównanie Architektur
Narysuj na papierze:
- Architekturę przeglądarki Chrome
- Architekturę Node.js
- Porównaj: V8 jest w obu!

### Ćwiczenie 2: Event Loop Diagram
Utwórz diagram pokazujący:
1. Główny wątek
2. Event Loop
3. Zdarzenia (timer, I/O, network)

### Ćwiczenie 3: Zastosowania
Dla każdego zastosowania wymień 2 przykłady:
- REST API: ← ?
- Real-time: ← ?
- CLI: ← ?

**Odpowiedzi (ukryte):**
- REST API: Facebook API, Twitter API
- Real-time: Discord, Google Docs
- CLI: npm, webpack

## 8. CZĘSTE BŁĘDY

### Błąd 1: "Node.js to kolejny JavaScript"
❌ Nieprawda! Node.js to **runtime** dla JavaScriptu, nie język.

### Błąd 2: "Node.js jest single-threaded = wolny"
❌ Niekoniecznie! Event Loop + asynchroniczność = szybko i efektywnie.

### Błąd 3: "Node.js może robić wszystko co Python"
✅ Prawie! Ale Node.js specjalizuje się w I/O-bound aplikacjach (serwery, API).

### Błąd 4: "Event Loop to magia"
❌ To po prostu system kolejkowania! Wytłumaczony w kroku 5.

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Node.js to runtime JavaScript dla serwerów  
✅ Architektura: V8 + libuv + system  
✅ Event Loop pozwala na równoczesną obsługę wielu operacji  
✅ Node.js jest idealny dla REST API i real-time aplikacji  
✅ Przeglądarka ≠ Node.js (inne API, inne możliwości)  

## 10. NASTĘPNA LEKCJA

**Lekcja 1.2: Instalacja i first steps**
- Zainstalujesz Node.js na Windows 11
- Uruchomisz REPL
- Stworzysz pierwszy program "Hello World"

---

**Godzina**: 30-40 min  
**Typ**: Teoretyczna + wizualizacja  
**Następna lekcja**: Za 1-2 dni