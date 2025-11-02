# 7.3-html-23bcs12579-625b
 Develop real-time chat using WebSocket connections. (Socket.io)

realtime-chat/
│
├── backend/
│   ├── server.js
│
└── frontend/
    ├── src/
    │   ├── App.js
    │   ├── Chat.js
    │   └── index.js

    
server.js
const express = require("express");
const http = require("http");
const { Server } = require("socket.io");
const cors = require("cors");

const app = express();
app.use(cors());

const server = http.createServer(app);
const io = new Server(server, {
  cors: {
    origin: "http://localhost:3000", // React frontend
    methods: ["GET", "POST"]
  }
});

io.on("connection", (socket) => {
  console.log("🟢 A user connected:", socket.id);

  // Receive message and broadcast to all
  socket.on("send_message", (data) => {
    console.log("📨 Message received:", data);
    io.emit("receive_message", data);
  });

  socket.on("disconnect", () => {
    console.log("🔴 User disconnected:", socket.id);
  });
});

const PORT = 5000;
server.listen(PORT, () => console.log(`✅ Server running on port ${PORT}`));


app.js
import React from "react";
import Chat from "./Chat";

function App() {
  return (
    <div style={{ textAlign: "center", marginTop: "50px" }}>
      <h1>💬 Real-Time Chat (Socket.io)</h1>
      <Chat />
    </div>
  );
}

export default App;


