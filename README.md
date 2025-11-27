# week6-assign-mern
week6 assign mern

diff --git a/server/package.json b/server/package.json
new file mode 100644
index 0000000..1111111
--- /dev/null
+++ b/server/package.json
@@ -0,0 +1,29 @@
+{
+  "name": "socketio-chat-server",
+  "version": "1.0.0",
+  "main": "server.js",
+  "scripts": {
+    "start": "node server.js",
+    "dev": "nodemon server.js"
+  },
+  "dependencies": {
+    "cors": "^2.8.5",
+    "dotenv": "^16.0.0",
+    "express": "^4.18.2",
+    "http": "0.0.1-security",
+    "socket.io": "^4.8.0"
+  },
+  "devDependencies": {
+    "nodemon": "^2.0.22"
+  }
+}
+
+diff --git a/server/server.js b/server/server.js
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/server/server.js
+@@ -0,0 +1,86 @@
+require('dotenv').config()
+const express = require('express')
+const http = require('http')
+const cors = require('cors')
+const { setupSocket } = require('./socket')
+
+const app = express()
+app.use(cors())
+app.use(express.json())
+
+app.get('/api/ping', (req, res) => res.json({ ok: true }))
+
+const server = http.createServer(app)
+
+// attach socket.io
+setupSocket(server)
+
+const PORT = process.env.PORT || 5000
+server.listen(PORT, () => console.log(`Server + Socket.io running on ${PORT}`))
+
+// Optional: simple in-memory route to list active users (for debugging)
+app.get('/api/active', (req, res) => {
+  try {
+    const users = require('./utils/activeUsers').list()
+    res.json(users)
+  } catch (e) { res.status(500).json({ error: e.message }) }
+})
+
+diff --git a/server/socket/index.js b/server/socket/index.js
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/server/socket/index.js
+@@ -0,0 +1,200 @@
+const { Server } = require('socket.io')
+const { addUser, removeUser, getUser, getUsersInRoom, setUserTyping, setUserRead } = require('../utils/activeUsers')
+
+function setupSocket(server) {
+  const io = new Server(server, {
+    cors: { origin: process.env.CLIENT_ORIGIN || '*' }
+  })
+
+  io.on('connection', (socket) => {
+    console.log('socket connected', socket.id)
+
+    // join-room with payload { name, room }
+    socket.on('join-room', ({ name, room }, ack) => {
+      if (!name || !room) return ack && ack({ error: 'Missing name or room' })
+      addUser({ id: socket.id, name, room })
+      socket.join(room)
+      // notify room of new user
+      io.to(room).emit('room-users', getUsersInRoom(room))
+      socket.to(room).emit('user-joined', { id: socket.id, name })
+      ack && ack({ ok: true })
+    })
+
+    // send-message payload { room, text, to (optional for private) }
+    socket.on('send-message', (payload, ack) => {
+      const user = getUser(socket.id)
+      if (!user) return ack && ack({ error: 'Not joined' })
+      const message = { id: Date.now().toString(), from: { id: user.id, name: user.name }, text: payload.text, createdAt: new Date().toISOString() }
+      if (payload.to) {
+        // private to socket id
+        socket.to(payload.to).emit('private-message', message)
+        ack && ack({ deliveredTo: payload.to })
+      } else {
+        io.to(user.room).emit('new-message', message)
+        ack && ack({ ok: true })
+      }
+    })
+
+    // typing indicator: { room, typing: true/false }
+    socket.on('typing', ({ typing }) => {
+      const user = getUser(socket.id)
+      if (!user) return
+      setUserTyping(socket.id, typing)
+      socket.to(user.room).emit('user-typing', { id: socket.id, name: user.name, typing })
+    })
+
+    // read receipt: { messageId }
+    socket.on('read', ({ messageId }) => {
+      const user = getUser(socket.id)
+      if (!user) return
+      setUserRead(socket.id, messageId)
+      // broadcast read to room
+      socket.to(user.room).emit('message-read', { messageId, by: { id: socket.id, name: user.name } })
+    })
+
+    // leave room / disconnect
+    socket.on('leave-room', () => {
+      const user = getUser(socket.id)
+      if (user) {
+        socket.leave(user.room)
+        removeUser(socket.id)
+        io.to(user.room).emit('room-users', getUsersInRoom(user.room))
+        socket.to(user.room).emit('user-left', { id: socket.id, name: user.name })
+      }
+    })
+
+    socket.on('disconnect', (reason) => {
+      const user = getUser(socket.id)
+      removeUser(socket.id)
+      if (user) {
+        io.to(user.room).emit('room-users', getUsersInRoom(user.room))
+        socket.to(user.room).emit('user-left', { id: socket.id, name: user.name })
+      }
+      console.log('socket disconnected', socket.id, reason)
+    })
+  })
+}
+
+module.exports = { setupSocket }
+
+diff --git a/server/utils/activeUsers.js b/server/utils/activeUsers.js
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/server/utils/activeUsers.js
+@@ -0,0 +1,200 @@
+// simple in-memory user store for sockets
+const users = new Map() // key: socketId -> { id, name, room, typing, lastRead: { messageId } }
+
+function addUser({ id, name, room }) {
+  users.set(id, { id, name, room, typing: false, lastRead: null })
+}
+
+function removeUser(id) {
+  users.delete(id)
+}
+
+function getUser(id) {
+  return users.get(id)
+}
+
+function getUsersInRoom(room) {
+  const list = []
+  for (const u of users.values()) if (u.room === room) list.push({ id: u.id, name: u.name, typing: u.typing, lastRead: u.lastRead })
+  return list
+}
+
+function setUserTyping(id, typing) {
+  const u = users.get(id)
+  if (u) u.typing = typing
+}
+
+function setUserRead(id, messageId) {
+  const u = users.get(id)
+  if (u) u.lastRead = messageId
+}
+
+function list() { return Array.from(users.values()) }
+
+module.exports = { addUser, removeUser, getUser, getUsersInRoom, setUserTyping, setUserRead, list }
+
+diff --git a/client/package.json b/client/package.json
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/client/package.json
+@@ -0,0 +1,30 @@
+{
+  "name": "socketio-chat-client",
+  "version": "0.0.0",
+  "private": true,
+  "scripts": {
+    "dev": "vite",
+    "build": "vite build",
+    "preview": "vite preview"
+  },
+  "dependencies": {
+    "react": "^18.2.0",
+    "react-dom": "^18.2.0",
+    "socket.io-client": "^4.8.0",
+    "react-router-dom": "^6.14.1"
+  },
+  "devDependencies": {
+    "vite": "^5.0.0"
+  }
+}
+
+diff --git a/client/.env b/client/.env
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/client/.env
+@@ -0,0 +1 @@
+VITE_SERVER=http://localhost:5000
+
+diff --git a/client/src/main.jsx b/client/src/main.jsx
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/client/src/main.jsx
+@@ -0,0 +1,22 @@
+import React from 'react'
+import { createRoot } from 'react-dom/client'
+import { BrowserRouter } from 'react-router-dom'
+import App from './App'
+import './index.css'
+
+createRoot(document.getElementById('root')).render(
+  <React.StrictMode>
+    <BrowserRouter>
+      <App />
+    </BrowserRouter>
+  </React.StrictMode>
+)
+
+diff --git a/client/src/index.css b/client/src/index.css
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/client/src/index.css
+@@ -0,0 +1,12 @@
+html,body,#root{height:100%}
+body{font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial;margin:0}
+.container{max-width:900px;margin:0 auto;padding:16px}
+.chat-box{border:1px solid #e5e7eb;padding:12px;border-radius:8px;height:60vh;display:flex;flex-direction:column}
+.messages{flex:1;overflow:auto;padding:8px}
+.message{padding:6px 8px;border-radius:6px;margin-bottom:8px}
+.my{background:#e0f2fe;align-self:flex-end}
+.other{background:#f3f4f6;align-self:flex-start}
+
+diff --git a/client/src/App.jsx b/client/src/App.jsx
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/client/src/App.jsx
+@@ -0,0 +1,40 @@
+import React from 'react'
+import { Routes, Route } from 'react-router-dom'
+import Home from './pages/Home'
+import Chat from './pages/Chat'
+
+export default function App(){
+  return (
+    <Routes>
+      <Route path="/" element={<Home/>} />
+      <Route path="/chat" element={<Chat/>} />
+    </Routes>
+  )
+}
+
+diff --git a/client/src/socket/socket.js b/client/src/socket/socket.js
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/client/src/socket/socket.js
+@@ -0,0 +1,20 @@
+import { io } from 'socket.io-client'
+
+const SERVER = import.meta.env.VITE_SERVER || 'http://localhost:5000'
+const socket = io(SERVER, { autoConnect: false })
+
+export function connect() { socket.connect(); return socket }
+export default socket
+
+diff --git a/client/src/pages/Home.jsx b/client/src/pages/Home.jsx
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/client/src/pages/Home.jsx
+@@ -0,0 +1,44 @@
+import React, { useState } from 'react'
+import { useNavigate } from 'react-router-dom'
+import { connect } from '../socket/socket'
+
+export default function Home(){
+  const [name, setName] = useState('')
+  const [room, setRoom] = useState('general')
+  const nav = useNavigate()
+
+  const start = () => {
+    if (!name.trim()) return alert('Enter name')
+    const socket = connect()
+    socket.emit('join-room', { name, room }, (res) => {
+      if (res && res.error) return alert(res.error)
+      // store user in sessionStorage for Chat page
+      sessionStorage.setItem('chat_user', JSON.stringify({ name, room }))
+      nav('/chat')
+    })
+  }
+
+  return (
+    <div className="container">
+      <h1>Socket.io Chat (Minimal)</h1>
+      <div style={{maxWidth:400}}>
+        <label>Name</label>
+        <input value={name} onChange={e=>setName(e.target.value)} style={{width:'100%',padding:8,marginBottom:8}} />
+        <label>Room</label>
+        <input value={room} onChange={e=>setRoom(e.target.value)} style={{width:'100%',padding:8,marginBottom:8}} />
+        <button onClick={start} style={{padding:8,background:'#2563eb',color:'#fff',borderRadius:6}}>Join Chat</button>
+      </div>
+    </div>
+  )
+}
+
+diff --git a/client/src/pages/Chat.jsx b/client/src/pages/Chat.jsx
+new file mode 100644
+index 0000000..1111111
+--- /dev/null
++++ b/client/src/pages/Chat.jsx
+@@ -0,0 +1,220 @@
+import React, { useEffect, useRef, useState } from 'react'
+import socket, { connect } from '../socket/socket'
+
+function Message({ m, mine }) {
+  return <div className={`message ${mine ? 'my' : 'other'}`}><strong>{m.from.name}</strong><div>{m.text}</div><small style={{opacity:0.7}}>{new Date(m.createdAt).toLocaleTimeString()}</small></div>
+}
+
+export default function Chat(){
+  const [messages, setMessages] = useState([])
+  const [text, setText] = useState('')
+  const [users, setUsers] = useState([])
+  const [typingUsers, setTypingUsers] = useState({})
+  const messagesRef = useRef()
+  const me = useRef(JSON.parse(sessionStorage.getItem('chat_user') || 'null'))
+
+  useEffect(() => {
+    if (!me.current) return
+    // ensure socket connected
+    if (!socket.connected) connect()
+
+    // listeners
+    const onNew = (m) => setMessages(prev => [...prev, m])
+    const onPrivate = (m) => setMessages(prev => [...prev, m])
+    const onUsers = (list) => setUsers(list)
+    const onTyping = ({ id, name, typing }) => setTypingUsers(prev => ({ ...prev, [id]: typing ? name : undefined }))
+    const onUserJoined = ({ id, name }) => setMessages(prev => [...prev, { from: { id: 'system', name: 'system' }, text: `${name} joined`, createdAt: new Date().toISOString() }])
+    const onUserLeft = ({ id, name }) => setMessages(prev => [...prev, { from: { id: 'system', name: 'system' }, text: `${name} left`, createdAt: new Date().toISOString() }])
+    const onRead = ({ messageId, by }) => setMessages(prev => prev.map(m => m.id === messageId ? { ...m, readBy: (m.readBy||[]).concat(by) } : m))
+
+    socket.on('new-message', onNew)
+    socket.on('private-message', onPrivate)
+    socket.on('room-users', onUsers)
+    socket.on('user-typing', onTyping)
+    socket.on('user-joined', onUserJoined)
+    socket.on('user-left', onUserLeft)
+    socket.on('message-read', onRead)
+
+    // load initial presence
+    socket.emit('join-room', { name: me.current.name, room: me.current.room }, () => {})
+
+    return () => {
+      socket.off('new-message', onNew)
+      socket.off('private-message', onPrivate)
+      socket.off('room-users', onUsers)
+      socket.off('user-typing', onTyping)
+      socket.off('user-joined', onUserJoined)
+      socket.off('user-left', onUserLeft)
+      socket.off('message-read', onRead)
+      socket.disconnect()
+    }
+  }, [])
+
+  useEffect(() => { if (messagesRef.current) messagesRef.current.scrollTop = messagesRef.current.scrollHeight }, [messages])
+
+  const send = () => {
+    if (!text.trim()) return
+    socket.emit('send-message', { text }, (res) => {
+      // ack: append message locally as from me
+      const msg = { id: Date.now().toString(), from: { id: 'me', name: me.current.name }, text, createdAt: new Date().toISOString() }
+      setMessages(prev => [...prev, msg])
+      setText('')
+    })
+  }
+
+  // typing indicator handler
+  let typingTimeout = useRef()
+  const onChange = (e) => {
+    setText(e.target.value)
+    socket.emit('typing', { typing: true })
+    clearTimeout(typingTimeout.current)
+    typingTimeout.current = setTimeout(() => socket.emit('typing', { typing: false }), 800)
+  }
+
+  const markRead = (messageId) => {
+    socket.emit('read', { messageId })
+  }
+
+  return (
+    <div className="container">
+      <h2>Room: {me.current?.room}</h2>
+      <div style={{display:'flex',gap:12}}>
+        <div style={{flex:1}}>
+          <div className="chat-box">
+            <div className="messages" ref={messagesRef}>
+              {messages.map(m => (
+                <div key={m.id} onMouseEnter={()=>markRead(m.id)}>
+                  <Message m={m} mine={m.from.name === me.current.name} />
+                  {m.readBy && m.readBy.length>0 && <small style={{opacity:0.7}}>Read by: {m.readBy.map(x=>x.name).join(', ')}</small>}
+                </div>
+              ))}
+            </div>
+            <div style={{marginTop:8, display:'flex', gap:8}}>
+              <input value={text} onChange={onChange} placeholder="Type a message" style={{flex:1,padding:8}} />
+              <button onClick={send} style={{padding:'8px 12px'}}>Send</button>
+            </div>
+          </div>
+          <div style={{marginTop:8}}>
+            {Object.values(typingUsers).filter(Boolean).length>0 && <div style={{fontStyle:'italic'}}>{Object.values(typingUsers).filter(Boolean).join(', ')} typing...</div>}
+          </div>
+        </div>
+
+        <div style={{width:220}}>
+          <div style={{padding:8,border:'1px solid #e5e7eb',borderRadius:8}}>
+            <h4>Users</h4>
+            {users.map(u=> (
+              <div key={u.id} style={{display:'flex',justifyContent:'space-between',alignItems:'center',padding:'6px 0'}}>
+                <div>{u.name}{u.typing? ' • typing':''}</div>
+                <div><button onClick={()=>{ /* send private message placeholder */ }} style={{fontSize:12}}>PM</button></div>
+              </div>
+            ))}
+          </div>
+        </div>
+      </div>
+    </div>
+  )
+}
+
+function Message({ m, mine }) {
+  return (
+    <div className={`message ${mine ? 'my' : 'other'}`}>
+      <strong>{m.from.name}</strong>
+      <div>{m.text}</div>
+      <small style={{opacity:0.6}}>{new Date(m.createdAt).toLocaleTimeString()}</small>
+    </div>
+  )
+}
+

# README.md

Below is a minimal README.md that will be created when this patch is applied.

```markdown
# Socket.io Chat Application (Minimal Scaffold)

This is a minimal full-stack real-time chat application built with **React**, **Node.js**, and **Socket.io**.
The patch provides the initial project structure for both **client** and **server**.

## 🚀 Features Included
- Real-time messaging using Socket.io
- User presence (join/leave notifications)
- Multiple chat rooms
- Typing indicators
- Read receipts (message delivered + seen)
- Basic login (username + room)

## 📂 Project Structure
```
socketio-chat/
├── client/                 # React front-end
│   ├── public/
│   └── src/
│       ├── components/
│       ├── context/
│       ├── hooks/
│       ├── pages/
│       ├── socket/
│       └── App.jsx
├── server/                 # Node + Socket.io back-end
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── socket/
│   ├── utils/
│   └── server.js
└── README.md
```

## 🛠 Setup Instructions

### 1️⃣ Clone the repository
```bash
git clone <your-classroom-repo-url>
cd socketio-chat
```

### 2️⃣ Apply the patch
Save `socketio-minimal.patch` in the root of your repository, then run:
```bash
git apply socketio-minimal.patch
git add .
git commit -m "Add minimal Socket.io chat scaffold (server + client)"
git push
```

---
## ▶️ Running the Server
```bash
cd server
npm install
npm run dev
```
Server will run on **http://localhost:5000**.

---
## ▶️ Running the Client
```bash
cd client
npm install
npm run dev
```
App will run on **http://localhost:5173**.

---
## 🧪 Testing the App
Open two or more browser tabs:  
``http://localhost:5173``  
Enter different usernames and join the same room.

You should see:
- Real-time messages
- Typing indicators
- Join/leave notifications
- Presence updates

---
## 📸 Screenshots (Add Yours)
Place your screenshots here before submission.

---
## 📚 Resources
- https://socket.io/docs/
- https://react.dev
- https://expressjs.com

---
This scaffold is intentionally minimal so you can extend it with:  
✔ Private DM  
✔ Image upload  
✔ JWT authentication  
✔ User database (MongoDB)
```


