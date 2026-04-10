# Chat Application Documentation  
**Stack:** Next.js + Redux Toolkit + Express.js + Google OAuth + Socket.io + MongoDB  

---

# 1. Overview

This project is a **real-time chat application** built with a modern full-stack architecture. It supports authentication via Google OAuth, real-time messaging, and scalable state management using Redux Toolkit.

---

# 2. Architecture

## Frontend (Next.js)
- UI rendering
- Global state management (Redux Toolkit)
- Real-time communication (Socket.io client)

## Backend (Express.js)
- Authentication (Google OAuth)
- REST APIs (users, chats, messages)
- WebSocket server (Socket.io)

## Database (MongoDB)
- Stores users, chats, and messages

---

# 3. Project Structure

/frontend  
  /app  
  /components  
  /lib  
    /features  
      authSlice.js  
      chatSlice.js  
      messageSlice.js  
      uiSlice.js  
    store.js  
    ReduxProvider.js  

/backend  
  /controllers  
  /models  
  /routes  
  /config  
  server.js  

---

# 4. Features

## Core Features
- Google OAuth authentication
- One-to-one chat
- Real-time messaging
- Conversation list
- Persistent login

## Advanced Features
- Typing indicators
- Online/offline status
- Notifications
- Optimistic UI updates

---

# 5. Authentication Flow (Google OAuth)

1. User clicks **Login with Google**  
2. Frontend redirects to backend `/auth/google`  
3. Backend authenticates via Google  
4. User data is stored/retrieved from DB  
5. Session or token is returned  
6. Frontend stores user in Redux  

---

# 6. Redux Toolkit Design

## Store Structure

state = {  
  auth: {  
    user,  
    token  
  },  
  chats: {  
    conversations,  
    activeChatId  
  },  
  messages: {  
    byChatId  
  },  
  ui: {  
    typingUsers,  
    loading  
  }  
}  

---

## Slices

### authSlice
- Handles login/logout  
- Stores user info  

### chatSlice
- Stores conversations  
- Tracks active chat  

### messageSlice
- Stores messages per chat  
- Handles new messages  

### uiSlice
- Typing indicators  
- UI states  

---

# 7. API Design (Backend)

## Auth
GET /auth/google  
GET /auth/google/callback  

## Chats
GET /chats  

## Messages
GET /messages/:chatId  
POST /messages  

---

# 8. Database Schema

## User
{  
  _id,  
  name,  
  email,  
  avatar  
}  

## Chat
{  
  _id,  
  members: [userId1, userId2]  
}  

## Message
{  
  _id,  
  chatId,  
  senderId,  
  text,  
  createdAt  
}  

---

# 9. Real-Time Communication

## Backend (Socket.io)
- Listens for connections  
- Broadcasts messages  

## Frontend
- Connects via socket  
- Listens for events:  
  - new_message  
  - typing  
  - user_online  

---

# 10. Data Fetching Strategy

Use one of:  
- RTK Query (recommended)  
- createAsyncThunk  

Responsibilities:  
- Fetch chats  
- Fetch messages  
- Send messages  

---

# 11. State Persistence

Use:  
redux-persist  

Purpose:  
- Keep user logged in after refresh  

---

# 12. Optimistic UI

When sending a message:  
1. Immediately add message to UI  
2. Send request to backend  
3. Confirm or rollback if failed  

---

# 13. Development Phases

## Phase 1: Setup
- Initialize frontend and backend  
- Install dependencies  

## Phase 2: Authentication
- Implement Google OAuth  
- Store user in DB  

## Phase 3: Redux Setup
- Create store and slices  

## Phase 4: REST APIs
- Chats and messages endpoints  

## Phase 5: Chat UI
- Build messaging interface  

## Phase 6: Real-Time
- Integrate Socket.io  

## Phase 7: Enhancements
- Typing indicators  
- Notifications  

---

# 14. Best Practices

- Keep slices modular  
- Normalize state (avoid deep nesting)  
- Separate server and UI state  
- Use middleware for side effects  
- Avoid unnecessary re-renders  

---

# 15. Future Improvements

- Group chats  
- File sharing  
- Message reactions  
- Read receipts  
- Push notifications  

---

# 16. Conclusion

This project demonstrates:  
- Scalable state management with Redux Toolkit  
- Real-time communication using WebSockets  
- Secure authentication with Google OAuth  
- Clean separation of frontend and backend  

It is a strong full-stack project suitable for production-level applications.  