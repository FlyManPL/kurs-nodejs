# TYDZIEŃ 14 - DZIEŃ 1-2: WebSockets Basics (ws library)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Rozumieć WebSockets vs HTTP
- Tworzyć WebSocket serwer
- Obsługiwać połączenia klientów
- Wysyłać/odbierać wiadomości
- Implementować aplikację chat

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM zainstalowane ✅
- ws library (npm install ws) ✅
- Postman lub Thunder Client ✅
- Browser z WebSocket support ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 HTTP vs WebSockets

```
HTTP REQUEST-RESPONSE:
Client → Server (żądanie) → Server → Client (odpowiedź)
         Połączenie się zamyka
         Client musi wysłać nowe żądanie

WEBSOCKETS (BIDIRECTIONAL):
Client ↔ Server (stałe połączenie)
Oboje mogą wysyłać w dowolnym momencie
Idealne dla real-time
```

### 4.2 WebSocket Lifecycle

```
1. Client wysyła WebSocket handshake
2. Server akceptuje (upgrade HTTP connection)
3. Stałe dwukierunkowe połączenie
4. Oboje mogą wysyłać frames
5. Client/Server zamyka połączenie
```

### 4.3 Message Types

```javascript
// Text frame
{ type: 'text', data: 'Hello' }

// Binary frame
{ type: 'binary', data: Buffer }

// Control frames
{ type: 'ping' }  // Keep-alive
{ type: 'pong' }  // Ping response
{ type: 'close' } // Zamknij połączenie
```

## 5. KROK PO KROKU

### Krok 1: Instalacja

```bash
npm install ws
```

### Krok 2: Prosty WebSocket Serwer

**Plik: `server.js`**

```javascript
const WebSocket = require('ws');
const http = require('http');

// ========================================
// CREATE HTTP SERVER
// ========================================
const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('WebSocket Server');
});

// ========================================
// CREATE WEBSOCKET SERVER
// ========================================
const wss = new WebSocket.Server({ server });

// ========================================
// HANDLE CONNECTION
// ========================================
wss.on('connection', (ws) => {
  console.log('👤 Client connected');
  
  // Send welcome message
  ws.send('Welcome to WebSocket server!');
  
  // ========================================
  // HANDLE INCOMING MESSAGES
  // ========================================
  ws.on('message', (message) => {
    console.log(`📨 Received: ${message}`);
    
    // Echo message back to client
    ws.send(`Server received: ${message}`);
  });
  
  // ========================================
  // HANDLE CLIENT DISCONNECT
  // ========================================
  ws.on('close', () => {
    console.log('👤 Client disconnected');
  });
  
  // ========================================
  // HANDLE ERRORS
  // ========================================
  ws.on('error', (error) => {
    console.error('❌ WebSocket error:', error);
  });
});

// ========================================
// START SERVER
// ========================================
const PORT = 3000;
server.listen(PORT, () => {
  console.log(`🚀 WebSocket server running on ws://localhost:${PORT}`);
});
```

### Krok 3: WebSocket Client (Browser)

**Plik: `client.html`**

```html
<!DOCTYPE html>
<html>
<head>
  <title>WebSocket Client</title>
  <style>
    body { font-family: Arial; padding: 20px; }
    #messages { border: 1px solid #ccc; height: 300px; overflow-y: auto; padding: 10px; }
    input { padding: 8px; width: 300px; }
    button { padding: 8px 15px; cursor: pointer; }
    .message { margin: 5px 0; }
  </style>
</head>
<body>
  <h1>WebSocket Chat</h1>
  
  <div id="messages"></div>
  <input type="text" id="input" placeholder="Type message...">
  <button onclick="sendMessage()">Send</button>
  
  <script>
    const ws = new WebSocket('ws://localhost:3000');
    
    // ========================================
    // CONNECTION ESTABLISHED
    // ========================================
    ws.onopen = () => {
      console.log('✅ Connected to server');
      addMessage('Connected to server', 'system');
    };
    
    // ========================================
    // RECEIVE MESSAGE
    // ========================================
    ws.onmessage = (event) => {
      console.log('📨 Received:', event.data);
      addMessage(event.data, 'server');
    };
    
    // ========================================
    // CONNECTION CLOSED
    // ========================================
    ws.onclose = () => {
      console.log('❌ Disconnected from server');
      addMessage('Disconnected', 'system');
    };
    
    // ========================================
    // ERROR
    // ========================================
    ws.onerror = (error) => {
      console.error('Error:', error);
      addMessage('Error: ' + error, 'error');
    };
    
    // ========================================
    // SEND MESSAGE
    // ========================================
    function sendMessage() {
      const input = document.getElementById('input');
      const message = input.value.trim();
      
      if (message && ws.readyState === WebSocket.OPEN) {
        ws.send(message);
        addMessage(message, 'client');
        input.value = '';
      }
    }
    
    // ========================================
    // DISPLAY MESSAGE
    // ========================================
    function addMessage(text, sender) {
      const div = document.getElementById('messages');
      const msg = document.createElement('div');
      msg.className = 'message';
      msg.innerHTML = `<strong>${sender}:</strong> ${text}`;
      div.appendChild(msg);
      div.scrollTop = div.scrollHeight;  // Auto scroll
    }
    
    // Allow Enter key
    document.getElementById('input').addEventListener('keypress', (e) => {
      if (e.key === 'Enter') sendMessage();
    });
  </script>
</body>
</html>
```

### Krok 4: Broadcast do wszystkich klientów

**Plik: `server-broadcast.js`**

```javascript
const WebSocket = require('ws');
const http = require('http');

const server = http.createServer();
const wss = new WebSocket.Server({ server });

// ========================================
// BROADCAST TO ALL CLIENTS
// ========================================
const broadcast = (data, sender = null) => {
  wss.clients.forEach((client) => {
    // Nie wysyłaj do sender (on już ma)
    if (client !== sender && client.readyState === WebSocket.OPEN) {
      client.send(data);
    }
  });
};

wss.on('connection', (ws) => {
  console.log(`Connected. Total clients: ${wss.clients.size}`);
  
  // Powiadom wszystkich że nowy user joined
  broadcast(
    JSON.stringify({
      type: 'user_joined',
      message: 'New user joined',
      users: wss.clients.size
    }),
    ws
  );
  
  ws.on('message', (message) => {
    console.log(`Message: ${message}`);
    
    // Prześlij do wszystkich
    broadcast(
      JSON.stringify({
        type: 'message',
        data: message,
        timestamp: new Date().toISOString()
      })
    );
  });
  
  ws.on('close', () => {
    console.log(`User left. Remaining: ${wss.clients.size}`);
    
    broadcast(
      JSON.stringify({
        type: 'user_left',
        users: wss.clients.size
      })
    );
  });
});

server.listen(3000, () => {
  console.log('🚀 WebSocket server on ws://localhost:3000');
});
```

### Krok 5: JSON Messages (Structured)

```javascript
// ========================================
// SERVER - Send JSON
// ========================================
ws.on('message', (message) => {
  try {
    const data = JSON.parse(message);
    
    switch(data.type) {
      case 'chat':
        broadcast(JSON.stringify({
          type: 'chat',
          user: data.user,
          message: data.message,
          timestamp: new Date()
        }));
        break;
        
      case 'typing':
        broadcast(JSON.stringify({
          type: 'typing',
          user: data.user
        }), ws);
        break;
        
      default:
        console.log('Unknown message type');
    }
  } catch (err) {
    console.error('Invalid JSON', err);
  }
});

// ========================================
// CLIENT - Send JSON
// ========================================
function sendMessage() {
  const message = {
    type: 'chat',
    user: 'John',
    message: 'Hello everyone!',
    timestamp: new Date()
  };
  
  if (ws.readyState === WebSocket.OPEN) {
    ws.send(JSON.stringify(message));
  }
}
```

### Krok 6: Heartbeat/Ping-Pong (Keep-Alive)

```javascript
// ========================================
// SERVER - Heartbeat
// ========================================
const heartbeat = (ws) => {
  ws.isAlive = true;
};

wss.on('connection', (ws) => {
  ws.isAlive = true;
  ws.on('pong', heartbeat);
});

// Check heartbeat every 30s
setInterval(() => {
  wss.clients.forEach((ws) => {
    if (ws.isAlive === false) {
      // Client didn't respond to ping
      return ws.terminate();
    }
    
    ws.isAlive = false;
    ws.ping();  // Send ping
  });
}, 30000);
```

### Krok 7: Private Messages

```javascript
// ========================================
// PRIVATE MESSAGE
// ========================================
const clients = new Map();  // Store client info

wss.on('connection', (ws) => {
  const clientId = Math.random().toString(36).substr(2, 9);
  clients.set(clientId, ws);
  
  ws.on('message', (message) => {
    const data = JSON.parse(message);
    
    if (data.type === 'private') {
      const targetClient = clients.get(data.to);
      
      if (targetClient && targetClient.readyState === WebSocket.OPEN) {
        targetClient.send(JSON.stringify({
          type: 'private_message',
          from: clientId,
          message: data.message
        }));
      }
    }
  });
  
  ws.on('close', () => {
    clients.delete(clientId);
  });
});
```

### Krok 8: Connected Users List

```javascript
// ========================================
// GET CONNECTED USERS
// ========================================
const getUsers = () => {
  return Array.from(wss.clients).map((client, index) => ({
    id: index,
    status: 'online'
  }));
};

wss.on('connection', (ws) => {
  ws.on('message', (message) => {
    const data = JSON.parse(message);
    
    if (data.type === 'get_users') {
      ws.send(JSON.stringify({
        type: 'users_list',
        users: getUsers()
      }));
    }
  });
  
  // Broadcast user list to all
  broadcast(JSON.stringify({
    type: 'users_list',
    users: getUsers()
  }));
});
```

### Krok 9: Error Handling

```javascript
// ========================================
// ERROR HANDLING
// ========================================
wss.on('connection', (ws) => {
  ws.on('message', (message) => {
    try {
      const data = JSON.parse(message);
      // Process message
    } catch (err) {
      ws.send(JSON.stringify({
        type: 'error',
        message: 'Invalid JSON format'
      }));
    }
  });
  
  ws.on('error', (error) => {
    console.error('WebSocket error:', error.message);
  });
});

// Global error handler
process.on('uncaughtException', (err) => {
  console.error('Uncaught Exception:', err);
  process.exit(1);
});
```

### Krok 10: Production Ready

```javascript
const WebSocket = require('ws');
const http = require('http');

// ========================================
// WITH HEARTBEAT + ERROR HANDLING
// ========================================
const server = http.createServer();
const wss = new WebSocket.Server({ 
  server,
  perMessageDeflate: false  // Compression
});

const clients = new Set();

wss.on('connection', (ws) => {
  clients.add(ws);
  ws.isAlive = true;
  
  ws.on('pong', () => {
    ws.isAlive = true;
  });
  
  ws.on('message', (message) => {
    try {
      const data = JSON.parse(message);
      // Handle message
      clients.forEach(client => {
        if (client.readyState === WebSocket.OPEN) {
          client.send(JSON.stringify(data));
        }
      });
    } catch (err) {
      console.error('Message error:', err);
    }
  });
  
  ws.on('close', () => {
    clients.delete(ws);
  });
});

// Heartbeat
setInterval(() => {
  clients.forEach(ws => {
    if (!ws.isAlive) return ws.terminate();
    ws.isAlive = false;
    ws.ping();
  });
}, 30000);

server.listen(3000);
```

## 6. KOD DO SKOPIOWANIA

### Kompletny Chat Server

```javascript
const WebSocket = require('ws');
const http = require('http');

const server = http.createServer();
const wss = new WebSocket.Server({ server });

const broadcast = (data, sender = null) => {
  wss.clients.forEach(client => {
    if (client !== sender && client.readyState === WebSocket.OPEN) {
      client.send(data);
    }
  });
};

wss.on('connection', (ws) => {
  broadcast(JSON.stringify({ type: 'join', users: wss.clients.size }), ws);
  
  ws.on('message', msg => {
    broadcast(JSON.stringify({ type: 'msg', data: msg }));
  });
  
  ws.on('close', () => {
    broadcast(JSON.stringify({ type: 'leave', users: wss.clients.size }));
  });
});

server.listen(3000);
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Echo Server

1. Stwórz WebSocket serwer
2. Odbierz wiadomość
3. Wyślij echo

### Ćwiczenie 2: Broadcast

1. Implement broadcast
2. Multiple clients
3. All receive message

### Ćwiczenie 3: Structured Messages

1. JSON messages
2. Different types
3. Process by type

## 8. CZĘSTE BŁĘDY

### Błąd 1: Zapomnienie aktualizacji stanu

```javascript
// ❌ BŁĄD - wiadomość wysłana do offline clienta
ws.send('Hello');  // Bez sprawdzenia

// ✅ DOBRZE
if (ws.readyState === WebSocket.OPEN) {
  ws.send('Hello');
}
```

### Błąd 2: Brakuje error handler

```javascript
// ❌ BŁĄD - aplikacja się wyłączy
ws.on('message', (msg) => {
  JSON.parse(msg);  // Może throw
});

// ✅ DOBRZE
ws.on('message', (msg) => {
  try {
    JSON.parse(msg);
  } catch (err) {
    ws.send('Invalid JSON');
  }
});
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ WebSocket basics  
✅ Server creation  
✅ Broadcasting  
✅ JSON messages  
✅ Error handling  

## 10. NASTĘPNA LEKCJA

**Lekcja 14.2: Socket.IO (Advanced WebSockets)**
- Socket.IO library
- Namespaces
- Rooms

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 3-4