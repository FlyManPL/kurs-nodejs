# TYDZIEŃ 1 - DZIEŃ 6-7: Sesja Praktyczna - Projekt

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Integrować wiele modułów w jeden projekt
- Pracować z danymi JSON
- Organizować większą aplikację
- Debugować problemy
- Wdrażać dobre praktyki

## 2. CZAS POTRZEBNY

**60 minut** (40 min kodowanie + 20 min testowanie)

## 3. WYMAGANE NARZĘDZIA

- Node.js ✅
- VSCode
- Command Prompt
- Wiedza z lekcji 1.1-1.3

## 4. KONCEPCJE DO NAUKI

### 4.1 Struktura projektu

Duży projekt ma jasną strukturę:

```
zadania-projekt/
├── app.js              (główny plik)
├── managers/           (logika biznesowa)
│   ├── tasksManager.js
│   └── userManager.js
├── utils/              (narzędzia)
│   ├── validator.js
│   └── formatter.js
├── data/               (dane)
│   ├── tasks.json
│   └── users.json
└── README.md           (dokumentacja)
```

### 4.2 JSON - format danych

JSON = JavaScript Object Notation

```json
{
  "id": 1,
  "title": "Nauka Node.js",
  "completed": false,
  "priority": "high"
}
```

Node.js może czytać/pisać JSON:

```javascript
// Czytaj JSON
const fs = require('fs');
const data = JSON.parse(fs.readFileSync('data.json', 'utf8'));

// Pisz JSON
fs.writeFileSync('data.json', JSON.stringify(data, null, 2));
```

## 5. KROK PO KROKU

### Projekt: Manager Zadań

**Cel:** Aplikacja do zarządzania zadaniami (TODO app) w konsoli

### Krok 1: Struktura folderów

```bash
# Command Prompt
mkdir todo-project
cd todo-project
mkdir managers utils data
```

### Krok 2: Utwórz `utils/validator.js`

**Plik:** `utils/validator.js`

```javascript
// Walidacja danych

function validateTask(title) {
  if (!title || title.trim() === '') {
    throw new Error('Tytuł zadania nie może być pusty');
  }
  if (title.length > 100) {
    throw new Error('Tytuł jest zbyt długi (max 100 znaków)');
  }
  return true;
}

function validateId(id) {
  if (!Number.isInteger(id) || id <= 0) {
    throw new Error('ID musi być liczbą dodatnią');
  }
  return true;
}

function validatePriority(priority) {
  const valid = ['low', 'medium', 'high'];
  if (!valid.includes(priority)) {
    throw new Error(`Priorytet musi być: ${valid.join(', ')}`);
  }
  return true;
}

module.exports = {
  validateTask,
  validateId,
  validatePriority
};
```

### Krok 3: Utwórz `utils/formatter.js`

**Plik:** `utils/formatter.js`

```javascript
// Formatowanie wyników

function formatTask(task) {
  const status = task.completed ? '✅' : '⭕';
  const priority = getPriorityIcon(task.priority);
  return `${status} [${task.id}] ${task.title} ${priority}`;
}

function getPriorityIcon(priority) {
  const icons = {
    'high': '🔴',
    'medium': '🟡',
    'low': '🟢'
  };
  return icons[priority] || '⚪';
}

function formatStats(tasks) {
  const total = tasks.length;
  const completed = tasks.filter(t => t.completed).length;
  const pending = total - completed;
  const percentage = total > 0 ? Math.round((completed / total) * 100) : 0;

  return `
╔════════════════════════════╗
║      STATYSTYKI ZADAŃ      ║
╠════════════════════════════╣
║ Razem:      ${String(total).padEnd(18)}║
║ Wykonane:   ${String(completed).padEnd(18)}║
║ Do zrobienia: ${String(pending).padEnd(16)}║
║ Postęp:     ${String(percentage + '%').padEnd(18)}║
╚════════════════════════════╝`;
}

function printHeader(title) {
  console.log(`\n${'='.repeat(40)}`);
  console.log(`  ${title}`);
  console.log(`${'='.repeat(40)}\n`);
}

module.exports = {
  formatTask,
  getPriorityIcon,
  formatStats,
  printHeader
};
```

### Krok 4: Utwórz `managers/tasksManager.js`

**Plik:** `managers/tasksManager.js`

```javascript
const fs = require('fs');
const path = require('path');
const validator = require('../utils/validator');

const DATA_FILE = path.join(__dirname, '../data/tasks.json');

class TasksManager {
  constructor() {
    this.tasks = this.loadTasks();
  }

  // Załaduj zadania z pliku
  loadTasks() {
    try {
      if (!fs.existsSync(DATA_FILE)) {
        return [];
      }
      const data = fs.readFileSync(DATA_FILE, 'utf8');
      return JSON.parse(data);
    } catch (error) {
      console.error('Błąd wczytywania zadań:', error.message);
      return [];
    }
  }

  // Zapisz zadania do pliku
  saveTasks() {
    try {
      const dir = path.dirname(DATA_FILE);
      if (!fs.existsSync(dir)) {
        fs.mkdirSync(dir, { recursive: true });
      }
      fs.writeFileSync(DATA_FILE, JSON.stringify(this.tasks, null, 2));
    } catch (error) {
      console.error('Błąd zapisywania zadań:', error.message);
    }
  }

  // Dodaj nowe zadanie
  addTask(title, priority = 'medium') {
    validator.validateTask(title);
    validator.validatePriority(priority);

    const newTask = {
      id: this.getNextId(),
      title,
      priority,
      completed: false,
      createdAt: new Date().toISOString()
    };

    this.tasks.push(newTask);
    this.saveTasks();
    return newTask;
  }

  // Oznacz jako wykonane
  completeTask(id) {
    validator.validateId(id);
    const task = this.tasks.find(t => t.id === id);
    if (!task) throw new Error(`Zadanie o ID ${id} nie znalezione`);
    task.completed = true;
    task.completedAt = new Date().toISOString();
    this.saveTasks();
    return task;
  }

  // Usuń zadanie
  deleteTask(id) {
    validator.validateId(id);
    const index = this.tasks.findIndex(t => t.id === id);
    if (index === -1) throw new Error(`Zadanie o ID ${id} nie znalezione`);
    const deleted = this.tasks.splice(index, 1);
    this.saveTasks();
    return deleted[0];
  }

  // Edytuj zadanie
  updateTask(id, updates) {
    validator.validateId(id);
    const task = this.tasks.find(t => t.id === id);
    if (!task) throw new Error(`Zadanie o ID ${id} nie znalezione`);

    if (updates.title) {
      validator.validateTask(updates.title);
      task.title = updates.title;
    }
    if (updates.priority) {
      validator.validatePriority(updates.priority);
      task.priority = updates.priority;
    }

    this.saveTasks();
    return task;
  }

  // Pobierz wszystkie zadania
  getAllTasks() {
    return this.tasks;
  }

  // Pobierz zadania do zrobienia
  getPendingTasks() {
    return this.tasks.filter(t => !t.completed);
  }

  // Pobierz wykonane zadania
  getCompletedTasks() {
    return this.tasks.filter(t => t.completed);
  }

  // Szukaj zadań
  searchTasks(query) {
    return this.tasks.filter(t =>
      t.title.toLowerCase().includes(query.toLowerCase())
    );
  }

  // Pobierz statystyki
  getStats() {
    const total = this.tasks.length;
    const completed = this.getCompletedTasks().length;
    const pending = this.getPendingTasks().length;
    const percentage = total > 0 ? Math.round((completed / total) * 100) : 0;

    return {
      total,
      completed,
      pending,
      percentage
    };
  }

  // Wewnętrzna: Pobierz następny ID
  getNextId() {
    if (this.tasks.length === 0) return 1;
    return Math.max(...this.tasks.map(t => t.id)) + 1;
  }
}

module.exports = TasksManager;
```

### Krok 5: Utwórz `app.js`

**Plik:** `app.js` (główny plik)

```javascript
const TasksManager = require('./managers/tasksManager');
const formatter = require('./utils/formatter');

const manager = new TasksManager();

// MENU APLIKACJI
console.clear();
formatter.printHeader('📋 MANAGER ZADAŃ');

try {
  // Test 1: Dodaj zadania
  formatter.printHeader('1. Dodawanie zadań');
  console.log('Dodaję zadania...');
  
  const task1 = manager.addTask('Naucz się Node.js', 'high');
  console.log(`✅ Dodano: ${formatter.formatTask(task1)}`);

  const task2 = manager.addTask('Przeczytaj dokumentację', 'medium');
  console.log(`✅ Dodano: ${formatter.formatTask(task2)}`);

  const task3 = manager.addTask('Zrób projekt z Express', 'high');
  console.log(`✅ Dodano: ${formatter.formatTask(task3)}`);

  const task4 = manager.addTask('Odpoczynek', 'low');
  console.log(`✅ Dodano: ${formatter.formatTask(task4)}`);

  // Test 2: Wyświetl wszystkie
  formatter.printHeader('2. Wszystkie zadania');
  const all = manager.getAllTasks();
  all.forEach(task => {
    console.log('  ' + formatter.formatTask(task));
  });

  // Test 3: Oznacz jako wykonane
  formatter.printHeader('3. Oznaczanie zadań');
  console.log('Oznaczam zadania 1 i 2 jako wykonane...');
  manager.completeTask(1);
  manager.completeTask(2);
  console.log('✅ Oznaczono!');

  // Test 4: Zadania do zrobienia
  formatter.printHeader('4. Zadania do zrobienia');
  const pending = manager.getPendingTasks();
  pending.forEach(task => {
    console.log('  ' + formatter.formatTask(task));
  });

  // Test 5: Zadania wykonane
  formatter.printHeader('5. Zadania wykonane');
  const completed = manager.getCompletedTasks();
  completed.forEach(task => {
    console.log('  ' + formatter.formatTask(task));
  });

  // Test 6: Szukaj
  formatter.printHeader('6. Wyszukiwanie');
  const searched = manager.searchTasks('Node');
  console.log('Wyniki wyszukiwania dla "Node":');
  searched.forEach(task => {
    console.log('  ' + formatter.formatTask(task));
  });

  // Test 7: Edytuj
  formatter.printHeader('7. Edycja zadania');
  console.log('Edytuję zadanie 3...');
  manager.updateTask(3, { title: 'Zrób projekty z Express i MongoDB', priority: 'high' });
  const edited = manager.getAllTasks()[2];
  console.log('  ' + formatter.formatTask(edited));

  // Test 8: Statystyki
  formatter.printHeader('8. Statystyki');
  const stats = manager.getStats();
  console.log(formatter.formatStats(manager.getAllTasks()));

  // Test 9: Usuń
  formatter.printHeader('9. Usuwanie zadania');
  console.log('Usuwam zadanie 4...');
  manager.deleteTask(4);
  console.log('✅ Usunięto!');

  // Test 10: Finalne statystyki
  formatter.printHeader('10. Finalne statystyki');
  const finalStats = manager.getStats();
  console.log(formatter.formatStats(manager.getAllTasks()));

  console.log('\n✅ Wszystkie testy powiodły się!');
  console.log('📁 Dane zapisane w: data/tasks.json\n');

} catch (error) {
  console.error(`\n❌ BŁĄD: ${error.message}\n`);
}
```

### Krok 6: Utwórz plik `data/tasks.json`

**Plik:** `data/tasks.json` (będzie utworzony automatycznie, ale możesz zacząć z pustym)

```json
[]
```

### Krok 7: Uruchom!

```bash
node app.js
```

**Oczekiwany output:**

```
========================================
      📋 MANAGER ZADAŃ
========================================

========================================
1. Dodawanie zadań
========================================

Dodaję zadania...
✅ Dodano: ⭕ [1] Naucz się Node.js 🔴
✅ Dodano: ⭕ [2] Przeczytaj dokumentację 🟡
✅ Dodano: ⭕ [3] Zrób projekt z Express 🔴
✅ Dodano: ⭕ [4] Odpoczynek 🟢

... [więcej výstupu] ...

✅ Wszystkie testy powiodły się!
📁 Dane zapisane w: data/tasks.json
```

## 6. KOD DO SKOPIOWANIA

Cały kod jest wyżej! Skopiuj każdy plik dokładnie.

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Dodaj nową funkcję

Dodaj do `TasksManager`:

```javascript
sortByPriority() {
  const priority = { high: 3, medium: 2, low: 1 };
  return [...this.tasks].sort((a, b) => 
    priority[b.priority] - priority[a.priority]
  );
}
```

Testuj w `app.js`:
```javascript
const sorted = manager.sortByPriority();
sorted.forEach(task => console.log(formatter.formatTask(task)));
```

### Ćwiczenie 2: Dodaj deadline

Rozszerz strukturę zadania:

```javascript
{
  id: 1,
  title: 'Zadanie',
  priority: 'high',
  completed: false,
  deadline: '2024-12-31',  // Nowe!
  createdAt: '...'
}
```

### Ćwiczenie 3: Menu interaktywne

Dodaj proste menu (zaawansowane, opcjonalnie):

```javascript
const readline = require('readline');
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.question('Wpisz komendę: ', (answer) => {
  console.log(`Wybrałeś: ${answer}`);
  rl.close();
});
```

## 8. CZĘSTE BŁĘDY

### Błąd 1: "Cannot find module"

Sprawdź ścieżki:
```javascript
// ❌ BŁĄD
const manager = require('./managers/tasksManager.js');

// ✅ DOBRZE (zależy od lokacji!)
const manager = require('./managers/tasksManager');
```

### Błąd 2: JSON.parse error

```javascript
// ❌ Plik jest pusty lub niewłaściwy
JSON.parse('')

// ✅ Sprawdzaj
if (!fs.existsSync(file)) {
  return [];
}
```

### Błąd 3: Dane nie są zapisywane

Sprawdź czy wywoływasz `saveTasks()` po każdej zmianie!

### Błąd 4: Relative paths nie działają

```javascript
// ❌ Może nie działać
const file = './data/tasks.json';

// ✅ Zawsze działa
const path = require('path');
const file = path.join(__dirname, '../data/tasks.json');
```

## 9. PODSUMOWANIE

Co nauczyłeś się w TYGODNIU 1:

**Lekcja 1.1:**
✅ Architektura Node.js
✅ Event Loop
✅ Zastosowania

**Lekcja 1.2:**
✅ Instalacja Node.js
✅ REPL
✅ Pierwsze programy

**Lekcja 1.3:**
✅ Moduły CommonJS
✅ require() i module.exports
✅ Organizacja kodu

**Lekcja 1.4 (dzisiaj):**
✅ Struktura projektu
✅ Praca z JSON
✅ Integracja modułów
✅ Manager zadań

## 10. NASTĘPNA LEKCJA

**TYDZIEŃ 2: Wbudowane moduły**

Lekcja 2.1: Moduł FS (File System)
- Czytanie plików
- Pisanie plików
- Operacje na katalogach

---

**Godzina**: 60 min  
**Typ**: Praktyczna (projekt końcowy tygodnia)  
**Następna lekcja**: Za 1-2 dni (Tydzień 2)

🎉 **GRATULACJE! Ukończyłeś TYDZIEŃ 1!** 🎉