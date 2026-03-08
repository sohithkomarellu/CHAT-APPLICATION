# REAL-TIME CHAT APPLICATION

A Real-Time Chat Application developed using **Spring Boot** for backend and **HTML, CSS, JavaScript, and Bootstrap** for the frontend.  
This application allows multiple users to communicate instantly through **WebSocket-based messaging**.

---

## Features

### Chat Interface
- Real-time messaging between users
- Instant message broadcasting
- Responsive chat UI
- Messages appear without page refresh

### WebSocket Communication
- Bidirectional communication between client and server
- Message broadcasting to all connected users
- STOMP protocol for structured messaging
- SockJS support for browser compatibility

---

## Technologies Used

### Backend
- Java
- Spring Boot
- Spring WebSocket
- STOMP Messaging Protocol
- SockJS

### Frontend
- HTML
- CSS
- JavaScript
- Bootstrap

---



## How It Works

1. User opens the chat interface in the browser.
2. The client establishes a **WebSocket connection** with the Spring Boot server.
3. Messages are sent using the **STOMP protocol**.
4. The server broadcasts messages to all connected users.

---

## ▶️ How to Run the Project

### Clone the Repository

```
git clone https://github.com/yourusername/springboot-websocket-chat-app.git
```

### Navigate to the Project Folder

```
cd springboot-websocket-chat-app
```

### Run the Application

```
mvn spring-boot:run
```

### Open in Browser

```
http://localhost:8080/chat
```


---

## Developer

**SOHITH KOMARELLU**
