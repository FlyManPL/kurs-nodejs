# Kurs Node.JS

## Disclaimer

Kurs w całości powstał przy użyciu PerplexityAI. Użyte prompty to:

    Przygotuj mi plan nauki Node.JS. Znam podstawy programowania, natomiast nigdy nie miałem styczności z tym językiem. Na co dzień używam Windowsa 11, a dodatkowo posiadam domowy serwer RaspberyPI z zainstalowanym Dockerem, który może działać jako środowisko testowe. Rozpisz plan nauki na 20 tygodni. W ciągu tygodnia jestem w stanie poświęcić 2-3 sesje 30-45 minut każda.

***

    Rozpisz szczegółowo każdy z etapów nauki, dodając konkretne lekcje.

***

    Na podstawie załączonego dokumentu, przygotuj oddzielne pliki opisujące szczegółowo lekcje w tygodniu X. Każdy dokument powien zawierać:
    1. Cel lekcji – co się nauczysz
    2. Czas potrzebny – ile czasu zajmie
    3. Wymagane narzędzia – co będziesz potrzebować
    4. Koncepcje do nauki – teoria z diagramami
    5. Krok po kroku – instrukcje praktyczne
    6. Kod do skopiowania – gotowe przykłady
    7. Ćwiczenia praktyczne – zadania do wykonania
    8. Częste błędy – co może pójść źle
    9. Podsumowanie – co opanowałeś
    10. Następna lekcja – gdzie idziesz dalej
    Każda lekcja powinna być oddzielnym plikiem.
Gdzie `X` to kolejny numer tygodnia od 1 do 20.

***

Narzędzie wygenerowało poszczególne pliki, które po drobnych modyfikacjach zostały umieszczone w niniejszym repozytorium.

Poprawki będą wprowadzane na bieżąco, jak będę samodzielnie przechodził przez kurs.


## Szczegółowy 20-tygodniowy plan nauki Node.js

### **CZĘŚĆ I: FUNDAMENTY (Tygodnie 1–2)**

#### **[Tydzień 1: Wprowadzenie i architektura](Week01-Complete-Index.md)**

**[Lekcja 1.1: Czym jest Node.js?](Week01-Day1-Lesson1.1.md)**

- Zrozumienie różnicy między przeglądarką a serwerem
- Architektura Node.js: V8 Engine, libuv, event loop
- Zastosowania Node.js (API REST, real-time aplikacje, mikroserwisy)[^1][^2]

**[Lekcja 1.2: Instalacja i first steps](Week01-Day2-3-Lesson1.2.md)**

- Instalacja Node.js i NPM na Windows 11[^3]
- Pierwsze uruchomienie: `node -v`, `npm -v`
- REPL (Read-Eval-Print Loop): interaktywne testowanie kodu
- Uruchomienie pierwszego pliku: `node app.js`
- Program „Hello World" w pliku[^3]

**[Lekcja 1.3: Wprowadzenie do modułów](Week01-Day4-5-Lesson1.3.md)**

- System modułów CommonJS (`require`, `module.exports`)
- Tworzenie własnych modułów[^1]
- Ścieżka do modułu (relative vs absolute)
- Wbudowane moduły: `console`, `Math`

**[Lekcja 1.4: Sesja praktyczna](Week01-Day6-7-Lesson1.4.md)**

- Utwórz projekt folder: `calculator.js`
- Moduł do dodawania, odejmowania, mnożenia, dzielenia
- Główny plik importujący moduł i testujący funkcje

***

#### **[Tydzień 2: Wbudowane moduły Node.js](Week02-Complete-Index.md)**

**[Lekcja 2.1: Moduł FS (File System)](Week02-Day1-2-Lesson2.1.md)**

- Odczyt plików: `fs.readFile()`, `fs.readFileSync()`[^1]
- Zapis plików: `fs.writeFile()`, `fs.appendFile()`
- Usuwanie, przenoszenie plików
- Pracy z katalogami

**[Lekcja 2.2: Moduł Path i OS](Week02-Day3-4-Lesson2.2.md)**

- Obsługa ścieżek niezależnie od systemu operacyjnego (Windows/Linux)
- `path.join()`, `path.resolve()`, `path.basename()`
- Moduł OS: informacje o systemie, procesie[^1]

**[Lekcja 2.3: Moduł HTTP i Events](Week02-Day5-6-Lesson2.3.md)**

- Tworzenie prostego serwera HTTP[^1]
- Obsługa żądań i odpowiedzi
- EventEmitter: system zdarzeń w Node.js
- Tworzenie własnych emiterów zdarzeń

**[Lekcja 2.4: Sesja praktyczna](Week02-Day7-Lesson2.4.md)**

- Serwer HTTP zwracający prosty HTML
- Aplikacja do obsługi listy todos (zapis/odczyt z pliku JSON)
- Obsługa zdarzeń Custom Event Emitter

***

### **CZĘŚĆ II: ASYNCHRONICZNOŚĆ (Tygodnie 3–4)**

#### **[Tydzień 3: Callbacki, Promisy, Event Loop](Week03-Complete-Index.md)**

**[Lekcja 3.1: Event Loop i non-blocking I/O](Week03-Day1-2-Lesson3.1.md)**

- Zrozumienie modelu asynchronicznego Node.js
- Event Loop: makrotasks, microtasks, tick
- Blokujące vs nieblokujące operacje[^4]

**[Lekcja 3.2: Callbacki i Callback Hell](Week03-Day3-4-Lesson3.2.md)**

- Definiowanie callback functions
- Zagnieżdżanie callbacków (Callback Hell)[^4]
- Znaczenie kolejności asynchronicznych operacji
- Praktyk: operacje na plikach z callbackami

**[Lekcja 3.3: Promisy](Week03-Day5-6-Lesson3.3)**

- Budowa Promise: resolve, reject, pending
- then(), catch(), finally()[^4]
- Łańcuchowanie promisów
- Promise.all(), Promise.race()

**[Lekcja 3.4: Sesja praktyczna](Week03-Day7-Lesson3.4.md)**

- Zamienianie callback-based kodu na promisy
- Łańcuchowanie operacji na plikach
- Obsługiwanie błędów w Promise

***

#### **[Tydzień 4: Async/Await i zaawansowana asynchroniczność](Week04-Complete-Index.md)**

**[Lekcja 4.1: Async/Await](Week04-Day1-2-Lesson4.1.md)**

- Składnia `async` i `await`[^5][^4]
- Różnica od promisów
- Obsługa błędów w async/await (try/catch)
- Równoległa vs sekwencyjna wykonywanie

**[Lekcja 4.2: Obsługa błędów i edge cases](Week04-Day3-4-Lesson4.2)**

- Try/catch w pętlach
- Finally w async funkcjach
- Timeouty i ograniczenia czasowe
- Race conditions

**[Lekcja 4.3: Zaawansowane techniki](Week04-Day5-6-Lesson4.3.md)**

- Concurrent execution: `Promise.all()`, `Promise.allSettled()`
- Retry logic
- Debounce i throttle asynchronicznych operacji

**[Lekcja 4.4: Sesja praktyczna](Week04-Day7-Lesson4.4.md)**

- Refactoring callback-based kodu do async/await
- Aplikacja pobierająca dane z wielu źródeł równolegle
- Obsługa czasów oczekiwania i błędów

***

### **CZĘŚĆ III: NPM I PAKIETY (Tygodnie 5–6)**

#### **[Tydzień 5: NPM, package.json i fundamenty](Week05-Complete-Index.md)**

**[Lekcja 5.1: Inicjalizacja projektu](Week05-Day1-2-Lesson5.1.md)**

- `npm init` i `npm init -y`[^6][^7]
- Struktura `package.json`
- Pola: name, version, main, scripts, description
- Semantyczne wersjonowanie (semver)[^7]

**[Lekcja 5.2: Instalacja pakietów](Week05-Day3-4-Lesson5.2.md)**

- `npm install <package>` – domyślnie dependencies
- `npm install <package> --save-dev` – dev dependencies[^6][^7]
- `npm install` – instalacja wszystkich zależności
- `npm update` i `npm outdated`[^7]

**[Lekcja 5.3: Scripts i package.json](Week05-Day5-6-Lesson5.3.md)**

- Definiowanie scripts w `package.json`
- `npm run <script>`
- Popularne skrypty: start, dev, test, build
- Parametry i zmienne w skryptach[^6]

**[Lekcja 5.4: Sesja praktyczna](Week05-Day7-Lesson5.4.md)**

- Tworzenie nowego projektu z `npm init`
- Instalacja popularnych pakietów: `lodash`, `moment`, `axios`
- Skrypty do uruchamiania aplikacji

***

#### **[Tydzień 6: Zaawansowana zarządzanie pakietami](Week06-Complete-Index.md)**

**[Lekcja 6.1: Wersjonowanie i lock files](Week06-Day1-2-Lesson6.1.md)**

- `package-lock.json` i `npm-shrinkwrap.json`
- Znaczenie lock files w zespołach
- npm ci vs npm install

**[Lekcja 6.2: Środowisko i konfiguracja](Week06-Day3-4-Lesson6.2.md)**

- `.npmrc` – konfiguracja NPM
- Registry i private packages
- Autentykacja[^6]

**[Lekcja 6.3: Publikowanie własnych pakietów](Week06-Day5-6-Lesson6.3.md)**

- Przygotowanie pakietu do publikacji
- `npm publish`
- Licencje i dokumentacja

**[Lekcja 6.4: Sesja praktyczna](Week06-Day7-Lesson6.4)**

- Utworzenie prostego pakietu (np. helper functions)
- Konfiguracja `.npmrc`
- Publikacja testowego pakietu (na privatenym registry jeśli dostępny)

***

### **CZĘŚĆ IV: EXPRESS.JS I ROUTING (Tygodnie 7–8)**

#### **[Tydzień 7: Wprowadzenie do Express](Week07-Complete-Index.md)**

**[Lekcja 7.1: Podstawy Express.js](Week07-Day1-2-Lesson7.1.md)**

- Instalacja: `npm install express`
- Tworzenie aplikacji Express
- Metody HTTP: GET, POST, PUT, DELETE[^8]
- Struktura route handler: `(req, res) => {}`

**[Lekcja 7.2: Routing i parametry](Week07-Day3-4-Lesson7.2.md)**

- Definiowanie tras: `app.get()`, `app.post()`, etc.[^8]
- Query parametry: `req.query`
- Path parametry: `req.params`
- Wildcard routes i regex

**[Lekcja 7.3: Response handling](Week07-Day5-6-Lesson7.3)**

- `res.send()`, `res.json()`, `res.sendFile()`[^9]
- Status codes: 200, 201, 400, 404, 500
- Headers i cookies

**[Lekcja 7.4: Sesja praktyczna](Week07-Day7-Lesson7.4.md)**

- Serwer Express z 5+ trasami
- Aplikacja todo API (GET, POST)
- Testy w Postmanie

***

#### **[Tydzień 8: Middleware i zaawansowany routing](Week08-Complete-Index.md)**

**[Lekcja 8.1: Middleware](Week08-Day1-2-Lesson8.1.md)**

- Koncepcja middleware: `(req, res, next) => {}`[^10]
- Middleware na poziomie aplikacji
- Middleware na poziomie routera[^10]
- Order middleware (ważne!)

**[Lekcja 8.2: Router i modularna struktura](Week08-Day3-4-Lesson8.2.md)**

- `express.Router()` do tworzenia modułów tras[^8]
- Montowanie routerów: `app.use()`
- Separacja logiki na pliki

**[Lekcja 8.3: Obsługa błędów i plików statycznych](Week08-Day5-6-Lesson8.3.md)**

- Serwowanie plików statycznych: `express.static()`
- Error handling middleware
- 404 handler

**[Lekcja 8.4: Sesja praktyczna](Week08-Day7-Lesson8.4.md)**

- Aplikacja z wieloma routerami (users, posts, comments)
- Middleware do logowania żądań
- Serwowanie frontendu (HTML, CSS, JS)

***

### **CZĘŚĆ V: BAZY DANYCH (Tygodnie 9–10)**

#### **[Tydzień 9: MongoDB i Mongoose – fundamenty](Week09-Complete-Index.md)**

**[Lekcja 9.1: MongoDB basics](Week09-Day1-2-Lesson9.1)**

- Koncepcja: bazy dokumentowe vs relacyjne
- Collections i documents
- CRUD operacje: CREATE, READ, UPDATE, DELETE

**[Lekcja 9.2: Mongoose ODM](Week09-Day3-4-Lesson9.2.md)**

- Instalacja: `npm install mongoose`
- Połączenie do bazy: `mongoose.connect()`
- Schematy i modele[^11]
- SchemaTypes: String, Number, Date, Boolean, Array[^11]

**[Lekcja 9.3: CRUD z Mongoose](Week09-Day5-6-Lesson9.3)**

- `Model.create()` – tworzenie
- `Model.find()`, `Model.findById()`, `Model.findOne()` – odczyt[^12][^11]
- `Model.findByIdAndUpdate()` – aktualizacja
- `Model.findByIdAndDelete()` – usuwanie[^12]

**[Lekcja 9.4: Sesja praktyczna](Week09-Day7-Lesson9.4.md)**

- Połączenie do lokalnej MongoDB (lub MongoDB Atlas)
- Tworzenie schematu User
- CRUD operacje na użytkownikach
- Testowanie w Postmanie

***

#### **[Tydzień 10: Walidacja, relacje, zaawansowane Mongoose](Week10-Complete-Index.md)**

**[Lekcja 10.1: Walidacja danych](Week10-Day1-2-Lesson10.1.md)**

- Built-in validators: required, minlength, maxlength, match
- Custom validators
- Pre-save hooks

**[Lekcja 10.2: Relacje między dokumentami](Week10-Day3-4-Lesson10.2.md)**

- Embedding (denormalizacja)
- References (normalizacja)
- `populate()` do ładowania referencji[^11]

**[Lekcja 10.3: Indeksy i optymalizacja](Week10-Day5-6-Lesson10.3.md)**

- Indeksy unique
- Performance tuning

**[Lekcja 10.4: Sesja praktyczna](Week10-Day7-Lesson10.4.md)**

- Tworzenie relacji User -> Posts
- API z `populate()` dla zagnieżdżonych danych
- Walidacja przy tworzeniu/aktualizacji

***

### **CZĘŚĆ VI: AUTORYZACJA I BEZPIECZEŃSTWO (Tygodnie 11–12)**

#### **[Tydzień 11: Autoryzacja i JWT](Week11-Complete-Index.md)**

**[Lekcja 11.1: Hashing haseł](Week11-Day1-2-Lesson11.1.md)**

- `bcrypt` do hashowania haseł
- Instalacja: `npm install bcrypt`
- `bcrypt.hash()` i `bcrypt.compare()`

**[Lekcja 11.2: JWT (JSON Web Tokens)](Week11-Day3-4-Lesson11.2.md)**

- Instalacja: `npm install jsonwebtoken`[^13][^14]
- Struktura JWT: header, payload, signature
- Tworzenie tokenów: `jwt.sign()`[^14]
- Weryfikacja: `jwt.verify()`[^13]

**[Lekcja 11.3: Middleware autoryzacji](Week11-Day5-6-Lesson11.3.md)**

- Middleware do weryfikacji JWT[^13]
- Wyodrębnianie tokenu z headera Authorization
- Role-based access control (RBAC)

**[Lekcja 11.4: Sesja praktyczna](Week11-Day7-Lesson11.4.md)**

- Endpoint rejestracji z haszowaniem hasła
- Endpoint logowania zwracający JWT
- Protected route wymagająca JWT
- Refresh tokens

***

#### **[Tydzień 12: Testowanie i environment](Week12-Complete-Index.md)**

**[Lekcja 12.1: Środowisko i zmienne](Week12-Day1-2-Lesson12.1.md)**

- `.env` file i dotenv package[^15][^16][^17]
- `npm install dotenv`
- Ładowanie: `require('dotenv').config()`[^16]
- Dostęp: `process.env.VARIABLE_NAME`

**[Lekcja 12.2: Unit testing – Mocha i Chai](Week12-Day3-4-Lesson12.2.md)**

- Instalacja: `npm install mocha chai --save-dev`[^18][^19]
- Struktura testu: `describe()`, `it()`, `before()`, `after()`[^18]
- Assertions z Chai: `expect()`, `should`
- Uruchamianie testów: `npm test`

**[Lekcja 12.3: Testowanie modeli i routów](Week12-Day5-6-Lesson12.3.md)**

- Mockowanie danych
- Testowanie logiki biznesowej
- HTTP testing z biblioteka (`supertest`)[^18]

**[Lekcja 12.4: Sesja praktyczna](Week12-Day7-Lesson12.4.md)**

- Konfiguracja `.env` dla dev i test
- Unit testy dla modelów User
- Testy dla API autoryzacji

***

### **CZĘŚĆ VII: ZAAWANSOWANA API (Tygodnie 13–14)**

#### **[Tydzień 13: Walidacja, obsługa błędów, logging](Week13-Complete-Index.md)**

**[Lekcja 13.1: Walidacja danych](Week13-Day1-2-Lesson13.1.md)**

- Biblioteka `joi` lub `yup`
- Walidacja request body
- Middleware do walidacji

**[Lekcja 13.2: Globalna obsługa błędów](Week13-Day3-4-Lesson13.2.md)**

- Error handling middleware
- Custom error classes
- Statusy HTTP i error messages

**[Lekcja 13.3: Logging](Week13-Day5-6-Lesson13.3.md)**

- Biblioteka `winston` lub `morgan`
- Poziomy logowania: info, warn, error
- Zapis logów do pliku

**[Lekcja 13.4: Sesja praktyczna](Week13-Day7-Lesson13.4.md)**

- Express API z walidacją wszystkich endpointów
- Global error handler
- Logging żądań i błędów

***

#### **[Tydzień 14: RESTful API best practices](Week14-Complete-Index.md)**

**[Lekcja 14.1: Pagination, filtering, sorting](Week14-Day1-2-Lesson14.1.md)**

- Query parametry: `?page=1&limit=10`
- Filtrowanie: `?status=active`
- Sortowanie: `?sort=createdAt`

**[Lekcja 14.2: API versioning](Week14-Day3-4-Lesson14.2.md)**

- `/api/v1/`, `/api/v2/`
- Backward compatibility

**[Lekcja 14.3: Rate limiting](Week14-Day5-6-Lesson14.3.md)**

- Biblioteka `express-rate-limit`
- Ochrona przed DDoS

**[Lekcja 14.4: Sesja praktyczna](Week14-Day7-Lesson14.4.md)**

- Pełne CRUD API z zaawansowanymi query
- Pagination i filtering
- Rate limiting

***

### **CZĘŚĆ VIII: REAL-TIME I CACHING (Tygodnie 15–16)**

#### **[Tydzień 15: WebSockety i Socket.IO](Week15-Complete-Index.md)**

**[Lekcja 15.1: WebSockety basics](Week15-Day1-2-Lesson15.1.md)**

- Biblioteka `ws` do websocketów
- Instalacja: `npm install ws`[^20]
- Tworzenie serwera: `new WebSocket.Server()`[^20]
- Obsługa połączeń i wiadomości

**[Lekcja 15.2: Socket.IO](Week15-Day3-4-Lesson15.2.md)**

- Instalacja: `npm install socket.io`[^21][^20]
- Emit i on events[^21]
- Broadcasting do wszystkich klientów
- Private messaging między klientami

**[Lekcja 15.3: Real-time aplikacja](Week15-Day5-6-Lesson15.3.md)**

- Aplikacja chat[^21][^20]
- Notyfikacje real-time
- Presence (kto jest online)

**[Lekcja 15.4: Sesja praktyczna](Week15-Day7-Lesson15.4.md)**

- Chat aplikacja z Socket.IO
- Broadcast system for notifications
- Client-side JavaScript do WebSocketów

***

#### **[Tydzień 16: Redis i caching](Week16-Complete-Index.md)**

**[Lekcja 16.1: Redis basics](Week16-Day1-2-Lesson16.1.md)**

- Instalacja Redis (lub Docker)
- Połączenie: `npm install redis`[^22][^23][^24]
- SET i GET operacje[^24]
- Wygasanie kluczy (expiration)[^22]

**[Lekcja 16.2: Caching middleware](Week16-Day3-4-Lesson16.2.md)**

- Middleware do cachowania GET requests[^23][^22]
- Cache keys strategy
- Invalidacja cache

**[Lekcja 16.3: Session storage w Redis](Week16-Day5-6-Lesson16.3.md)**

- Przechowywanie sesji użytkownika
- Integracja z Express

**[Lekcja 16.4: Sesja praktyczna](Week16-Day7-Lesson16.4.md)**

- Caching GET endpoints API
- Session management z Redis
- Performance testing (z vs bez cache)

***

### **CZĘŚĆ IX: DOCKER I DEPLOYMENT (Tygodnie 17–18)**

#### **[Tydzień 17: Docker – fundamenty](Week17-Complete-Index.md)**

**[Lekcja 17.1: Koncepcja Docker](Week17-Day1-2-Lesson17.1.md)**

- Images i containers
- Dockerfile: FROM, RUN, COPY, EXPOSE, CMD[^25]
- `.dockerignore`

**[Lekcja 17.2: Budowanie obrazu Node.js](Week17-Day3-4-Lesson17.2.md)**

- Tworzenie Dockerfile dla Express API[^26][^25]
- Multi-stage builds do optymalizacji
- Building image: `docker build -t app .`

**[Lekcja 17.3: Uruchamianie na Raspberry Pi](Week17-Day5-6-Lesson17.3.md)**

- Docker dla ARM (Raspberry Pi)[^25][^26]
- Mapowanie portów: `-p 3000:3000`
- Environment variables w Docker: `-e PORT=3000`[^25]

**[Lekcja 17.4: Sesja praktyczna](Week17-Day7-Lesson17.4.md)**

- Dockerfile dla aplikacji Express + MongoDB
- Budowanie i testowanie lokalnie na Windows
- Uruchomienie na Raspberry Pi przez Docker

***

#### **[Tydzień 18: Docker Compose i zaawansowana konfiguracja](Week18-Complete-Index.md)**

**[Lekcja 18.1: Docker Compose](Week18-Day1-2-Lesson18.1.md)**

- `docker-compose.yml` dla multi-container setup
- Serwisy: Node.js app, MongoDB, Redis
- Networks i volumes

**[Lekcja 18.2: Optimalizacja obrazów](Week18-Day3-4-Lesson18.2.md)**

- Lightweight images (`node:alpine`)
- Layer caching
- Production vs development builds[^27]

**[Lekcja 18.3: Monitorowanie i logi](Week18-Day5-6-Lesson18.3.md)**

- Docker logs
- Health checks

**[Lekcja 18.4: Sesja praktyczna](Week18-Day7-Lesson18.4.md)**

- Docker Compose z Express, MongoDB, Redis
- Wdrażanie na Raspberry Pi
- Zarządzanie kontenerami

***

### **CZĘŚĆ X: PROJEKT KOŃCOWY I DALSZY ROZWÓJ (Tygodnie 19–20)**

#### **[Tydzień 19: Projekt końcowy – część 1](Week19-Complete-Index.md)**

**[Lekcja 19.1: Projektowanie aplikacji](Week19-Day1-2-Lesson19.1.md)**

- Wybór idei: np. blog, platforma społeczna, notki z kategoryzacją
- Specyfikacja API
- Diagram bazy danych

**[Lekcja 19.2: Implementacja backendu](Week19-Day3-4-Lesson19.2.md)**

- Express API ze wszystkimi CRUD operacjami
- Autoryzacja JWT
- Walidacja danych
- Obsługa błędów
- Logging

**[Lekcja 19.3: Integracja bazy i caching](Week19-Day5-7-Lesson19.3.md)**

- MongoDB z Mongoose
- Redis do cachowania
- Optymalizacja queries


***

#### **[Tydzień 20: Projekt końcowy – część 2 i dalszy rozwój](Week20-Complete-Index.md)**

**[Lekcja 20.1: Dockeryzacja i wdrożenie](Week20-Day1-2-Lesson20.1.md)**

- Dockerfile i docker-compose
- Uruchomienie na Raspberry Pi
- Environment production vs development

**[Lekcja 20.2: Frontend (opcjonalnie)](Week20-Day3-5-Lesson20.2.md)**

- Prostego frontendu HTML/CSS/JS
- Komunikacja z API
- Real-time features (Socket.IO)

**[Lekcja 20.3: Dalsze ścieżki nauki](Week20-Day6-7-Lesson20.3.md)**

- TypeScript w Node.js
- GraphQL jako alternatywa REST[^28][^29]
- Microservices
- Advanced patterns: Factory, Strategy, Observer
- Message queues: RabbitMQ, Apache Kafka
- Performance tuning i load testing


***

### **Dodatkowe zasoby dla każdego etapu**

- **Oficjalna dokumentacja**: nodejs.org, expressjs.com
- **Kursy wideo**: freeCodeCamp, Code with Mosh[^30]
- **Interaktywne tutoriale**: W3Schools, Codecademy[^31][^32]
- **Praktyka**: Github projekty, LeetCode (algorytmy)
- **Społeczność**: Stack Overflow, Reddit r/learnprogramming

***

### **Przydatne polecenia dla Raspberry Pi + Docker**

```bash
# Instalacja Dockera na Raspberry Pi
curl -sSL https://get.docker.com | sh

# Budowanie obrazu
docker build -t moja-app .

# Uruchomienie na Raspberry Pi
docker run -p 3000:3000 -e PORT=3000 moja-app

# Docker Compose
docker-compose up -d
```

Ten plan pozwala na konsekwentny, praktyczny rozwój umiejętności, z możliwością testowania każdego modułu na domowym serwerze.[^33] [^1]
<span style="display:none">[^34][^35][^36][^37][^38][^39][^40][^41][^42][^43][^44]</span>

<div align="center">⁂</div>

[^1]: https://www.youtube.com/watch?v=TlB_eWDSMt4

[^2]: https://nodejs.org/en/learn/getting-started/introduction-to-nodejs

[^3]: https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-beginners-tutorial

[^4]: https://www.digitalocean.com/community/tutorials/understanding-the-event-loop-callbacks-promises-and-async-await-in-javascript

[^5]: https://iximiuz.com/en/posts/from-callback-hell-to-async-await-heaven/

[^6]: https://www.tiny.cloud/blog/a-guide-to-npm-the-node-js-package-manager/

[^7]: https://www.freecodecamp.org/news/how-to-create-an-npm-library/

[^8]: https://expressjs.com/en/guide/routing.html

[^9]: https://www.freecodecamp.org/news/express-explained-with-examples-installation-routing-middleware-and-more/

[^10]: https://expressjs.com/en/guide/using-middleware.html

[^11]: https://www.geeksforgeeks.org/node-js/node-js-crud-operations-using-mongoose-and-mongodb-atlas/

[^12]: https://hevodata.com/learn/mongoose-crud-operations/

[^13]: https://blog.alexrusin.com/how-to-implement-json-web-token-jwt-authentication-in-node-js/

[^14]: https://www.geeksforgeeks.org/node-js/jwt-authentication-with-node-js/

[^15]: https://dev.to/saiful7778/managing-environment-variables-in-nodejs-with-dotenv-159e

[^16]: https://www.youtube.com/watch?v=vulFdi-U5hU

[^17]: https://www.freecodecamp.org/news/how-to-use-node-environment-variables-with-a-dotenv-file-for-node-js-and-npm/

[^18]: https://www.browserstack.com/guide/unit-testing-for-nodejs-using-mocha-and-chai

[^19]: https://blog.appsignal.com/2025/04/23/how-to-write-unit-tests-in-nodejs-using-mocha.html

[^20]: https://dev.to/imsushant12/websockets-socketio-and-real-time-communication-with-nodejs-4ea0

[^21]: http://danielnill.com/nodejs-tutorial-with-socketio

[^22]: https://dev.to/fredabod/building-a-redis-powered-nodejs-application-a-step-by-step-guide-4jeb

[^23]: https://semaphore.io/blog/nodejs-caching-layer-redis

[^24]: https://www.digitalocean.com/community/tutorials/how-to-implement-caching-in-node-js-using-redis

[^25]: https://www.freecodecamp.org/news/containerize-a-nodejs-application-using-docker/

[^26]: https://dev.to/burakboduroglu/dockerizing-a-nodejs-app-a-comprehensive-guide-for-easy-deployment-13o1

[^27]: https://betterstack.com/community/guides/scaling-nodejs/dockerize-nodejs/

[^28]: https://www.youtube.com/watch?v=UYQSVH6B1k4

[^29]: https://www.w3schools.com/nodejs/nodejs_graphql.asp

[^30]: https://codewithmosh.com/p/the-complete-node-js-course

[^31]: https://www.w3schools.com/nodejs/nodejs_syllabus.asp

[^32]: https://www.codecademy.com/learn/learn-node-js

[^33]: https://www.youtube.com/watch?v=f2EqECiTBL8

[^34]: https://www.tutorialsteacher.com/nodejs

[^35]: https://javascript.plainenglish.io/solve-the-asynchronous-exercises-in-a-simple-way-a376cfb6e72a

[^36]: https://www.youtube.com/watch?v=n0mB-RZhFa4

[^37]: https://www.youtube.com/watch?v=gIteoUkSM-k

[^38]: https://www.w3schools.com/nodejs/nodejs_api_auth.asp

[^39]: https://www.digitalocean.com/community/tutorials/nodejs-crud-operations-mongoose-mongodb-atlas

[^40]: https://nodejs.org/en/learn/getting-started/websocket

[^41]: https://dev.to/imsushant12/websockets-and-socketio-real-time-communication-with-nodejs-2j5f

[^42]: https://betterstack.com/community/guides/scaling-nodejs/graphql-express/

[^43]: https://kinsta.com/blog/what-is-npm/

[^44]: https://configu.com/blog/node-js-environment-variables-working-with-process-env-and-dotenv/

