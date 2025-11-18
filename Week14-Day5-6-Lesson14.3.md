# TYDZIEŃ 14 - DZIEŃ 5-6: Real-time Features (Presence, Notifications, Activity)

## 1. CEL LEKCJI

Po ukończeniu tej lekcji będziesz umieć:
- Implementować presence system
- Tworzyć notification system
- Śledzić aktywność użytkownika
- Implementować typing indicator
- Budować real-time aplikacje

## 2. CZAS POTRZEBNY

**50 minut** (10 min teoria + 40 min praktyka)

## 3. WYMAGANE NARZĘDZIA

- Node.js i NPM ✅
- Socket.IO ✅
- Redis (opcjonalnie) ✅

## 4. KONCEPCJE DO NAUKI

### 4.1 Presence System

```
Kto jest online?
- Alice: online
- Bob: online
- Charlie: offline

Jak pokazać?
- User list
- Status indicators
- Activity status
```

### 4.2 Notifications

```
Real-time alerts:
- New message
- Friend request
- Like/comment
- System alerts

Dostarczane w real-time za Socket.IO
```

### 4.3 Activity Tracking

```
- Typing indicator
- Last seen
- Currently viewing
- File being edited
```

## 5. KROK PO KROKU

### Krok 1: User Presence

**Plik: `server.js`**

```javascript
const io = socketIo(server);
const users = new Map();  // Store online users

io.on('connection', (socket) => {
  const userId = socket.handshake.auth.userId;
  
  // ========================================
  // USER JOINS - ADD TO ONLINE
  // ========================================
  users.set(socket.id, {
    id: userId,
    username: socket.handshake.auth.username,
    status: 'online',
    connectedAt: new Date()
  });
  
  // Broadcast user list
  io.emit('users_list', Array.from(users.values()));
  
  // ========================================
  // USER DISCONNECTS
  // ========================================
  socket.on('disconnect', () => {
    users.delete(socket.id);
    io.emit('users_list', Array.from(users.values()));
  });
  
  // ========================================
  // USER GOES AWAY (SET IDLE)
  // ========================================
  socket.on('away', () => {
    const user = users.get(socket.id);
    if (user) user.status = 'away';
    io.emit('users_list', Array.from(users.values()));
  });
  
  socket.on('back', () => {
    const user = users.get(socket.id);
    if (user) user.status = 'online';
    io.emit('users_list', Array.from(users.values()));
  });
});

// ========================================
// API ENDPOINT - GET ONLINE USERS
// ========================================
app.get('/api/users/online', (req, res) => {
  res.json({
    online: Array.from(users.values()),
    count: users.size
  });
});
```

### Krok 2: Typing Indicator

```javascript
io.on('connection', (socket) => {
  const room = socket.handshake.auth.room;
  socket.join(room);
  
  // ========================================
  // USER STARTS TYPING
  // ========================================
  socket.on('typing', (username) => {
    socket.broadcast.to(room).emit('user_typing', {
      username: username,
      socketId: socket.id
    });
  });
  
  // ========================================
  // USER STOPS TYPING
  // ========================================
  socket.on('stop_typing', (username) => {
    socket.broadcast.to(room).emit('user_stopped_typing', {
      username: username
    });
  });
});

// ========================================
// CLIENT
// ========================================
/*
let typingTimer;

document.getElementById('message').addEventListener('keydown', () => {
  socket.emit('typing', username);
  
  clearTimeout(typingTimer);
});

document.getElementById('message').addEventListener('keyup', () => {
  clearTimeout(typingTimer);
  
  typingTimer = setTimeout(() => {
    socket.emit('stop_typing', username);
  }, 1000);
});

socket.on('user_typing', (data) => {
  console.log(`${data.username} is typing...`);
});

socket.on('user_stopped_typing', (data) => {
  console.log(`${data.username} stopped typing`);
});
*/
```

### Krok 3: Notifications

**Plik: `server.js`**

```javascript
// ========================================
// NOTIFICATION SYSTEM
// ========================================
const notifications = new Map();  // userId -> [notifications]

// Helper function
const sendNotification = (userId, notification) => {
  // Send real-time if online
  const userSockets = Array.from(io.of('/').connected.values())
    .filter(socket => socket.handshake.auth.userId === userId);
  
  userSockets.forEach(socket => {
    socket.emit('notification', notification);
  });
  
  // Save to DB for offline delivery
  if (!notifications.has(userId)) {
    notifications.set(userId, []);
  }
  notifications.get(userId).push(notification);
};

io.on('connection', (socket) => {
  const userId = socket.handshake.auth.userId;
  
  // ========================================
  // SEND FRIEND REQUEST
  // ========================================
  socket.on('send_friend_request', (toUserId, message) => {
    sendNotification(toUserId, {
      type: 'friend_request',
      from: userId,
      message: message || 'Wants to be your friend',
      timestamp: new Date()
    });
  });
  
  // ========================================
  // LIKE POST
  // ========================================
  socket.on('like_post', (postId, postAuthorId) => {
    sendNotification(postAuthorId, {
      type: 'like',
      from: userId,
      postId: postId,
      message: 'Liked your post',
      timestamp: new Date()
    });
  });
  
  // ========================================
  // NEW MESSAGE
  // ========================================
  socket.on('send_message', (toUserId, message) => {
    sendNotification(toUserId, {
      type: 'message',
      from: userId,
      message: message,
      timestamp: new Date()
    });
  });
  
  // ========================================
  // GET PENDING NOTIFICATIONS
  // ========================================
  socket.on('get_notifications', () => {
    const userNotifications = notifications.get(userId) || [];
    socket.emit('notifications', userNotifications);
  });
});
```

### Krok 4: Activity Status

```javascript
io.on('connection', (socket) => {
  const userId = socket.handshake.auth.userId;
  
  // ========================================
  // TRACK LAST SEEN
  // ========================================
  const lastSeen = new Map();
  
  socket.on('disconnect', () => {
    lastSeen.set(userId, new Date());
    
    // Broadcast user went offline
    io.emit('user_offline', {
      userId: userId,
      lastSeen: lastSeen.get(userId)
    });
  });
  
  // ========================================
  // TRACK CURRENT ACTIVITY
  // ========================================
  socket.on('viewing', (page) => {
    io.emit('user_activity', {
      userId: userId,
      activity: 'viewing',
      page: page
    });
  });
  
  socket.on('editing', (documentId) => {
    io.emit('user_activity', {
      userId: userId,
      activity: 'editing',
      documentId: documentId
    });
  });
});
```

### Krok 5: Online Status Persistence (Redis)

```javascript
const redis = require('redis');
const client = redis.createClient();

io.on('connection', (socket) => {
  const userId = socket.handshake.auth.userId;
  
  // ========================================
  // SET USER ONLINE IN REDIS
  // ========================================
  client.setex(
    `user:${userId}:online`,
    3600,  // 1 hour TTL
    socket.id
  );
  
  // ========================================
  // GET ALL ONLINE USERS
  // ========================================
  socket.on('get_online_users', async () => {
    // Scan for user:*:online keys
    const keys = await client.keys('user:*:online');
    const onlineUsers = keys.map(key => 
      key.replace('user:', '').replace(':online', '')
    );
    
    socket.emit('online_users', onlineUsers);
  });
  
  socket.on('disconnect', () => {
    client.del(`user:${userId}:online`);
  });
});
```

### Krok 6: Notification Center UI

```html
<!-- Notification UI -->
<div id="notifications" style="position: fixed; top: 20px; right: 20px; width: 300px; z-index: 9999;">
</div>

<script>
  const notificationCenter = {
    add: (notification) => {
      const div = document.createElement('div');
      div.className = 'notification';
      div.style.cssText = 'background: #fff; border: 1px solid #ddd; padding: 15px; margin: 5px 0; border-radius: 5px;';
      
      let icon = '📢';
      let title = '';
      
      switch(notification.type) {
        case 'message':
          icon = '💬';
          title = 'New message';
          break;
        case 'friend_request':
          icon = '👥';
          title = 'Friend request';
          break;
        case 'like':
          icon = '❤️';
          title = 'Someone liked your post';
          break;
      }
      
      div.innerHTML = `
        <strong>${icon} ${title}</strong>
        <p>${notification.message}</p>
        <small>${new Date(notification.timestamp).toLocaleTimeString()}</small>
      `;
      
      document.getElementById('notifications').appendChild(div);
      
      // Auto remove after 5s
      setTimeout(() => div.remove(), 5000);
    }
  };
  
  socket.on('notification', (notif) => {
    notificationCenter.add(notif);
  });
</script>
```

### Krok 7: Presence in Rooms

```javascript
io.on('connection', (socket) => {
  socket.on('join_room', (room) => {
    socket.join(room);
    
    // Get room members
    const members = io.sockets.adapter.rooms.get(room);
    const memberCount = members ? members.size : 0;
    
    // Broadcast joined
    io.to(room).emit('room_member_joined', {
      socketId: socket.id,
      memberCount: memberCount,
      members: Array.from(members || [])
    });
  });
  
  socket.on('leave_room', (room) => {
    socket.leave(room);
    
    const members = io.sockets.adapter.rooms.get(room);
    
    io.to(room).emit('room_member_left', {
      socketId: socket.id,
      memberCount: members ? members.size : 0
    });
  });
});
```

### Krok 8: Read Receipts

```javascript
io.on('connection', (socket) => {
  socket.on('message_read', (messageId, conversationId) => {
    socket.broadcast.to(conversationId).emit('message_read', {
      messageId: messageId,
      readBy: socket.id,
      readAt: new Date()
    });
  });
  
  socket.on('message_delivered', (messageId) => {
    socket.emit('message_delivered', {
      messageId: messageId,
      deliveredAt: new Date()
    });
  });
});
```

### Krok 9: User Status

```javascript
// User statuses: online, away, dnd, offline
const userStatus = new Map();

io.on('connection', (socket) => {
  const userId = socket.handshake.auth.userId;
  
  socket.on('set_status', (status) => {
    if (['online', 'away', 'dnd'].includes(status)) {
      userStatus.set(userId, {
        status: status,
        updatedAt: new Date()
      });
      
      io.emit('user_status_changed', {
        userId: userId,
        status: status
      });
    }
  });
});
```

### Krok 10: Notification Preferences

```javascript
// User preferences for notifications
const notificationPrefs = new Map();

socket.on('set_notification_pref', (type, enabled) => {
  if (!notificationPrefs.has(userId)) {
    notificationPrefs.set(userId, {});
  }
  
  notificationPrefs.get(userId)[type] = enabled;
});

// Before sending notification
const sendNotification = (userId, notification) => {
  const prefs = notificationPrefs.get(userId) || {};
  
  if (prefs[notification.type] === false) {
    return;  // User disabled this type
  }
  
  // Send notification...
};
```

## 6. PODSUMOWANIE

Co nauczyłeś się dzisiaj:

✅ Presence system  
✅ Typing indicator  
✅ Notifications  
✅ Activity tracking  
✅ Read receipts  

## 7. ĆWICZENIA PRAKTYCZNE

### Ćwiczenie 1: Presence

1. Online user list
2. Status indicators
3. Last seen

### Ćwiczenie 2: Notifications

1. Notification center
2. Different types
3. Preferences

### Ćwiczenie 3: Activity

1. Typing indicator
2. User viewing
3. Edit tracking

## 8. PODSUMOWANIE TYGODNIA 14

Co nauczyłeś się:

**Lekcja 14.1:**
✅ WebSockets basics  
✅ Broadcasting  
✅ JSON messages  

**Lekcja 14.2:**
✅ Socket.IO library  
✅ Namespaces  
✅ Rooms  

**Lekcja 14.3 (dzisiaj):**
✅ Presence system  
✅ Notifications  
✅ Activity tracking  

---

**Godzina**: 50 min  
**Typ**: Praktyczna  
**Następna lekcja**: Dzień 7 (Projekt)