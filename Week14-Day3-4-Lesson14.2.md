# TYDZIEŃ 14 - DZIEŃ 3-4: Socket.IO (Advanced WebSockets)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Używać Socket.IO library
- Tworzyć namespaces
- Używać rooms
- Implementować acknowledgments
- Budować real-time aplikacje

## 2. CZAS POTRZEBNY

**55 minut** (10 min teoria + 45 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- socket.io (npm install socket.io) ✅
- socket.io-client ✅
- Browser DevTools ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Socket.IO vs WebSocket

```
WEBSOCKET:
- Lower level
- Mniej features
- Szybsze
- Konfiguracja ręczna

SOCKET.IO:
- Higher level
- Rooms, namespaces, ack
- Fallback mechanisms
- Automatic reconnection
```

### 4.2 Namespaces

```
/           → Default namespace
/chat       → Chat namespace
/notifications → Notifications namespace

Każdy namespace to oddzielna komunikacja
```

### 4.3 Rooms

```
Namespace /chat
  - Room "room1" (users: alice, bob)
  - Room "room2" (users: charlie)
  - User alice może być w obu roomach
```

## 5. KROK PO KROKU

### Krok 1: Instalacja

```bash
npm install socket.io
npm install socket.io-client  # Dla clienta
```

### Krok 2: Prosty Socket.IO Server

**Plik: `server.js`**

```javascript
const express = require('express');
const http = require('http');
const socketIo = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = socketIo(server, {
  cors: { origin: '*' }
});

// ========================================
// DEFAULT NAMESPACE
// ========================================
io.on('connection', (socket) => {
  console.log(`✅ User connected: ${socket.id}`);
  
  // Send welcome
  socket.emit('message', 'Welcome to Socket.IO!');
  
  // Receive message
  socket.on('message', (data) => {
    console.log(`📨 ${data}`);
    
    // Broadcast to all
    io.emit('message', `User: ${data}`);
  });
  
  socket.on('disconnect', () => {
    console.log(`❌ User disconnected: ${socket.id}`);
  });
});

server.listen(3000, () => {
  console.log('🚀 Server on port 3000');
});
```

### Krok 3: Socket.IO Client (HTML)

```html
<script src="https://cdn.socket.io/4.5.4/socket.io.min.js"></script>

<script>
  const socket = io('http://localhost:3000');
  
  socket.on('connect', () => {
    console.log('Connected!');
  });
  
  socket.on('message', (data) => {
    console.log('Message:', data);
  });
  
  socket.on('disconnect', () => {
    console.log('Disconnected');
  });
  
  function sendMessage(msg) {
    socket.emit('message', msg);
  }
</script>
```

### Krok 4: Namespaces

**Plik: `server-ns.js`**

```javascript
const io = socketIo(server);

// ========================================
// CHAT NAMESPACE
// ========================================
io.of('/chat').on('connection', (socket) => {
  console.log('User joined chat:', socket.id);
  
  socket.on('message', (msg) => {
    // Broadcast w namespace
    io.of('/chat').emit('message', msg);
  });
});

// ========================================
// NOTIFICATIONS NAMESPACE
// ========================================
io.of('/notifications').on('connection', (socket) => {
  console.log('User subscribed to notifications:', socket.id);
  
  socket.on('notify', (data) => {
    io.of('/notifications').emit('notification', data);
  });
});

// ========================================
// ADMIN NAMESPACE
// ========================================
io.of('/admin').on('connection', (socket) => {
  console.log('Admin connected:', socket.id);
});
```

**Client:**

```javascript
const chatSocket = io('http://localhost:3000/chat');
const notifySocket = io('http://localhost:3000/notifications');
const adminSocket = io('http://localhost:3000/admin');

chatSocket.emit('message', 'Hello chat!');
notifySocket.emit('notify', { type: 'alert', text: 'New user!' });
```

### Krok 5: Rooms

```javascript
io.on('connection', (socket) => {
  // ========================================
  // JOIN ROOM
  // ========================================
  socket.on('join_room', (room) => {
    socket.join(room);
    console.log(`User joined room: ${room}`);
    
    // Notify room
    io.to(room).emit('message', `User ${socket.id} joined`);
  });
  
  // ========================================
  // SEND TO ROOM
  // ========================================
  socket.on('room_message', (room, msg) => {
    io.to(room).emit('message', msg);
  });
  
  // ========================================
  // LEAVE ROOM
  // ========================================
  socket.on('leave_room', (room) => {
    socket.leave(room);
    io.to(room).emit('message', `User ${socket.id} left`);
  });
});
```

### Krok 6: Acknowledgments

```javascript
// ========================================
// SERVER
// ========================================
io.on('connection', (socket) => {
  socket.on('get_data', (callback) => {
    // Send data + callback
    callback({
      status: 'success',
      data: [1, 2, 3]
    });
  });
});

// ========================================
// CLIENT
// ========================================
socket.emit('get_data', (response) => {
  console.log('Response:', response);  // { status: 'success', data: [...] }
});
```

### Krok 7: Broadcasting

```javascript
io.on('connection', (socket) => {
  // ========================================
  // EMIT TO ALL (INCLUDING SENDER)
  // ========================================
  socket.on('message', (msg) => {
    io.emit('message', msg);
  });
  
  // ========================================
  // EMIT TO ALL EXCEPT SENDER
  // ========================================
  socket.on('typing', () => {
    socket.broadcast.emit('user_typing', socket.id);
  });
  
  // ========================================
  // EMIT TO SPECIFIC SOCKET
  // ========================================
  socket.on('private_msg', (to, msg) => {
    io.to(to).emit('private_message', {
      from: socket.id,
      message: msg
    });
  });
  
  // ========================================
  // EMIT TO ROOM
  // ========================================
  socket.on('room_msg', (room, msg) => {
    io.to(room).emit('message', msg);
  });
});
```

### Krok 8: Middleware

```javascript
io.use((socket, next) => {
  const token = socket.handshake.auth.token;
  
  if (isValidToken(token)) {
    next();
  } else {
    next(new Error('Authentication error'));
  }
});

io.on('connection', (socket) => {
  // Only authenticated users reach here
});

// Client
const socket = io('http://localhost:3000', {
  auth: {
    token: 'your-token-here'
  }
});
```

### Krok 9: Complete Chat Application

```javascript
// ========================================
// SERVER
// ========================================
const io = socketIo(server);
const rooms = new Map();

io.on('connection', (socket) => {
  console.log(`User connected: ${socket.id}`);
  
  // User joins room
  socket.on('join_room', (room, username) => {
    socket.join(room);
    
    if (!rooms.has(room)) {
      rooms.set(room, []);
    }
    
    rooms.get(room).push({
      id: socket.id,
      username: username
    });
    
    // Notify all in room
    io.to(room).emit('user_joined', {
      username: username,
      users: rooms.get(room).length
    });
  });
  
  // Message in room
  socket.on('room_message', (room, msg) => {
    io.to(room).emit('message', {
      username: msg.username,
      text: msg.text,
      timestamp: new Date()
    });
  });
  
  // User left room
  socket.on('leave_room', (room, username) => {
    socket.leave(room);
    
    if (rooms.has(room)) {
      const users = rooms.get(room);
      const index = users.findIndex(u => u.id === socket.id);
      if (index > -1) users.splice(index, 1);
    }
    
    io.to(room).emit('user_left', {
      username: username,
      users: rooms.get(room)?.length || 0
    });
  });
  
  socket.on('disconnect', () => {
    console.log(`User disconnected: ${socket.id}`);
  });
});

// ========================================
// CLIENT HTML
// ========================================
/*
<input type="text" id="username" placeholder="Username">
<input type="text" id="room" placeholder="Room name">
<button onclick="joinRoom()">Join</button>

<div id="messages"></div>
<input type="text" id="message" placeholder="Type message...">
<button onclick="sendMessage()">Send</button>

<script>
  const socket = io('http://localhost:3000');
  let currentRoom = null;
  let username = null;
  
  function joinRoom() {
    username = document.getElementById('username').value;
    currentRoom = document.getElementById('room').value;
    
    socket.emit('join_room', currentRoom, username);
  }
  
  function sendMessage() {
    const text = document.getElementById('message').value;
    socket.emit('room_message', currentRoom, { username, text });
    document.getElementById('message').value = '';
  }
  
  socket.on('message', (msg) => {
    const div = document.createElement('div');
    div.textContent = `${msg.username}: ${msg.text}`;
    document.getElementById('messages').appendChild(div);
  });
  
  socket.on('user_joined', (data) => {
    console.log(`${data.username} joined. Users: ${data.users}`);
  });
  
  socket.on('user_left', (data) => {
    console.log(`${data.username} left. Users: ${data.users}`);
  });
</script>
*/
```

### Krok 10: Reconnection

```javascript
const socket = io('http://localhost:3000', {
  reconnection: true,
  reconnectionDelay: 1000,
  reconnectionDelayMax: 5000,
  reconnectionAttempts: 5
});

socket.on('disconnect', () => {
  console.log('Disconnected - will retry');
});

socket.on('connect', () => {
  console.log('Reconnected!');
});

socket.on('connect_error', (error) => {
  console.error('Connection error:', error);
});
```

## 6. KOD DO SKOPIOWANIA

### Kompletny Setup

```javascript
const io = socketIo(server);

io.on('connection', (socket) => {
  socket.emit('welcome', 'Connected!');
  
  socket.on('message', (msg) => {
    io.emit('message', msg);
  });
  
  socket.on('join_room', (room) => {
    socket.join(room);
    io.to(room).emit('joined', socket.id);
  });
  
  socket.on('disconnect', () => {
    console.log('Disconnected:', socket.id);
  });
});
```

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Namespaces

1. Stwórz 2+ namespaces
2. Emit w każdym
3. Client subscribe

### Ćwiczenie 2: Rooms

1. Join/leave rooms
2. Message specific room
3. Get room info

### Ćwiczenie 3: Chat App

1. Multiple rooms
2. User list
3. Typing indicator

## 8. CZĘSTE BŁĘDY

### Błąd 1: CORS nie skonfigurowany

```javascript
// ❌ BŁĄD - CORS error
const io = socketIo(server);

// ✅ DOBRZE
const io = socketIo(server, {
  cors: { origin: '*' }
});
```

### Błąd 2: Zły room syntax

```javascript
// ❌ BŁĄD - emit do siebie
socket.emit('message', msg);

// ✅ DOBRZE - broadcast
io.to(room).emit('message', msg);
```

## 9. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Socket.IO basics  
✅ Namespaces  
✅ Rooms  
✅ Broadcasting  
✅ Chat application  

## 10. NASTĘPNA LEKCJA

**Lekcja 14.3: Real-time Features (Notifications, Presence)**
- Presence system
- Notifications
- Activity tracking

---

**Godzina**: 55 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 5-6