# TYDZIEŃ 14 - DZIEŃ 7: Sesja praktyczna - Real-time Chat Application

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Budować kompletną chat aplikację
- Integrować WebSockets + HTTP
- Implementować wszystkie features
- Deployować aplikację
- Testować real-time features

## 2. CZAS POTRZEBNY

**90 minut** (70 min kodowanie + 20 min testing)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Socket.IO ✅
- Express ✅
- MongoDB ✅

## 4. PROJEKT: Real-time Chat Application

Pełna aplikacja z:
- Multiple rooms/channels
- User presence
- Typing indicators
- Notifications
- Message history
- Online status

## 5. STRUKTURA

```
chat-app/
├── server/
│   ├── models/
│   │   ├── User.js
│   │   ├── Message.js
│   │   └── Room.js
│   ├── routes/
│   │   └── api.js
│   ├── socket/
│   │   └── events.js
│   ├── app.js
│   └── server.js
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
└── .env
```

## 6. IMPLEMENTACJA

### Server Setup

```javascript
// server.js
const express = require('express');
const http = require('http');
const socketIo = require('socket.io');
const mongoose = require('mongoose');

const app = express();
const server = http.createServer(app);
const io = socketIo(server, { cors: { origin: '*' } });

app.use(express.static('public'));
app.use(express.json());

// MongoDB
mongoose.connect(process.env.MONGODB_URI);

// Socket.IO events
require('./socket/events')(io);

server.listen(3000, () => console.log('🚀 Server on port 3000'));
```

### Models

```javascript
// models/User.js
const userSchema = new Schema({
  username: String,
  online: Boolean,
  lastSeen: Date,
  rooms: [{ type: Schema.Types.ObjectId, ref: 'Room' }]
});

// models/Message.js
const messageSchema = new Schema({
  content: String,
  sender: { type: Schema.Types.ObjectId, ref: 'User' },
  room: { type: Schema.Types.ObjectId, ref: 'Room' },
  timestamp: { type: Date, default: Date.now },
  read: Boolean
});

// models/Room.js
const roomSchema = new Schema({
  name: String,
  description: String,
  members: [{ type: Schema.Types.ObjectId, ref: 'User' }],
  createdAt: { type: Date, default: Date.now }
});
```

### Socket Events

```javascript
// socket/events.js
const handleSocketEvents = (io) => {
  const users = new Map();
  
  io.on('connection', (socket) => {
    console.log(`User connected: ${socket.id}`);
    
    // Join room
    socket.on('join_room', async (roomId, username) => {
      socket.join(roomId);
      users.set(socket.id, { username, roomId });
      
      io.to(roomId).emit('user_joined', {
        username,
        users: Array.from(users.values()).filter(u => u.roomId === roomId)
      });
      
      // Save to DB
      const message = await Message.create({
        content: `${username} joined`,
        room: roomId,
        isSystem: true
      });
      
      io.to(roomId).emit('message', message);
    });
    
    // Send message
    socket.on('send_message', async (roomId, content) => {
      const user = users.get(socket.id);
      
      const message = await Message.create({
        content,
        sender: user.userId,
        room: roomId
      });
      
      io.to(roomId).emit('message', message);
    });
    
    // Typing indicator
    socket.on('typing', (roomId, username) => {
      socket.broadcast.to(roomId).emit('user_typing', username);
    });
    
    // Stop typing
    socket.on('stop_typing', (roomId) => {
      socket.broadcast.to(roomId).emit('user_stopped_typing');
    });
    
    // Disconnect
    socket.on('disconnect', () => {
      const user = users.get(socket.id);
      if (user) {
        io.to(user.roomId).emit('user_left', {
          username: user.username
        });
      }
      users.delete(socket.id);
    });
  });
};

module.exports = handleSocketEvents;
```

### Frontend

```html
<!DOCTYPE html>
<html>
<head>
  <title>Real-time Chat</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: Arial; background: #f0f0f0; }
    
    .container { display: flex; height: 100vh; }
    
    .sidebar {
      width: 250px;
      background: #2c3e50;
      color: white;
      padding: 20px;
      overflow-y: auto;
    }
    
    .rooms { margin-top: 20px; }
    .room { padding: 10px; cursor: pointer; background: #34495e; margin: 5px 0; border-radius: 5px; }
    .room.active { background: #3498db; }
    
    .chat {
      flex: 1;
      display: flex;
      flex-direction: column;
      background: white;
    }
    
    .header {
      background: #3498db;
      color: white;
      padding: 15px;
      border-bottom: 1px solid #ddd;
    }
    
    .messages {
      flex: 1;
      padding: 20px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
    }
    
    .message {
      margin: 10px 0;
      padding: 10px;
      background: #ecf0f1;
      border-radius: 5px;
      max-width: 70%;
    }
    
    .message.own {
      align-self: flex-end;
      background: #3498db;
      color: white;
    }
    
    .typing {
      font-style: italic;
      color: #999;
      padding: 5px;
    }
    
    .input-area {
      padding: 20px;
      border-top: 1px solid #ddd;
      display: flex;
      gap: 10px;
    }
    
    input { flex: 1; padding: 10px; border: 1px solid #ddd; border-radius: 5px; }
    button { padding: 10px 20px; background: #3498db; color: white; border: none; border-radius: 5px; cursor: pointer; }
  </style>
</head>
<body>
  <div class="container">
    <div class="sidebar">
      <h3>Rooms</h3>
      <div class="rooms" id="rooms"></div>
      <h3 style="margin-top: 20px;">Users Online</h3>
      <div id="users"></div>
    </div>
    
    <div class="chat">
      <div class="header">
        <h2 id="room-title">Select a room</h2>
        <p id="user-status"></p>
      </div>
      
      <div class="messages" id="messages"></div>
      <div id="typing" class="typing"></div>
      
      <div class="input-area">
        <input type="text" id="message-input" placeholder="Type message...">
        <button onclick="sendMessage()">Send</button>
      </div>
    </div>
  </div>
  
  <script src="https://cdn.socket.io/4.5.4/socket.io.min.js"></script>
  <script>
    const socket = io('http://localhost:3000');
    let currentRoom = null;
    let username = 'User' + Math.floor(Math.random() * 1000);
    
    const rooms = ['general', 'tech', 'random', 'help'];
    
    // Load rooms
    rooms.forEach(room => {
      const div = document.createElement('div');
      div.className = 'room';
      div.textContent = '#' + room;
      div.onclick = () => joinRoom(room, div);
      document.getElementById('rooms').appendChild(div);
    });
    
    function joinRoom(room, element) {
      currentRoom = room;
      document.querySelectorAll('.room').forEach(r => r.classList.remove('active'));
      element.classList.add('active');
      document.getElementById('room-title').textContent = '#' + room;
      document.getElementById('messages').innerHTML = '';
      
      socket.emit('join_room', room, username);
    }
    
    function sendMessage() {
      const input = document.getElementById('message-input');
      const content = input.value.trim();
      
      if (content && currentRoom) {
        socket.emit('send_message', currentRoom, content);
        input.value = '';
      }
    }
    
    // Typing indicator
    let typingTimer;
    document.getElementById('message-input').addEventListener('keydown', () => {
      socket.emit('typing', currentRoom, username);
      clearTimeout(typingTimer);
    });
    
    document.getElementById('message-input').addEventListener('keyup', () => {
      clearTimeout(typingTimer);
      typingTimer = setTimeout(() => {
        socket.emit('stop_typing', currentRoom);
      }, 1000);
    });
    
    // Socket events
    socket.on('message', (msg) => {
      const div = document.createElement('div');
      div.className = 'message';
      if (msg.sender && msg.sender.username === username) {
        div.classList.add('own');
      }
      div.textContent = `${msg.sender?.username || 'System'}: ${msg.content}`;
      document.getElementById('messages').appendChild(div);
      document.getElementById('messages').scrollTop = document.getElementById('messages').scrollHeight;
    });
    
    socket.on('user_joined', (data) => {
      console.log(`${data.username} joined`);
    });
    
    socket.on('user_typing', (username) => {
      document.getElementById('typing').textContent = `${username} is typing...`;
    });
    
    socket.on('user_stopped_typing', () => {
      document.getElementById('typing').textContent = '';
    });
    
    // Allow Enter to send
    document.getElementById('message-input').addEventListener('keypress', (e) => {
      if (e.key === 'Enter') sendMessage();
    });
  </script>
</body>
</html>
```

## 7. DEPLOYMENT

### Docker

```dockerfile
FROM node:18-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
EXPOSE 3000

CMD ["node", "server/server.js"]
```

## 8. TESTING CHECKLIST

```
✅ Multiple users
✅ Messages in real-time
✅ User presence
✅ Typing indicator
✅ Room switching
✅ Disconnect/reconnect
✅ Message history
```

## 9. PODSUMOWANIE TYGODNIA 14

Co nauczyłeś się:

**Lekcja 14.1:**
✅ WebSockets basics  

**Lekcja 14.2:**
✅ Socket.IO  

**Lekcja 14.3:**
✅ Real-time features  

**Lekcja 14.4 (dzisiaj):**
✅ Complete chat app  

---

**Status**: 🎉 TYDZIEŃ 14 - WEBSOCKETS OPANOWANY!

**Jesteś gotowy na Tydzień 15 (Caching & Redis)!**