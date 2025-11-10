# 💬 IntelliChat

**IntelliChat** is a full-featured, real-time chat application built using **Node.js**, **Express.js**, **Socket.io**, and **MongoDB**.  
It allows users to connect instantly, exchange messages, and share media — all within a secure, scalable, and modern backend system.

---

## 🚀 Features

- 🔐 **User Authentication** – Secure signup/login using JWT.  
- 💬 **Real-time Messaging** – Instant bi-directional communication using Socket.io.  
- 👀 **User Presence** – Online/offline status tracking.  
- 📸 **Media Uploads** – Image and file uploads powered by Cloudinary.  
- 🧑‍🤝‍🧑 **Group & Private Chats** – Supports one-to-one and group conversations.  
- 🕒 **Message Metadata** – Includes timestamps and sender info.  
- ⚙️ **Clean Modular Architecture** – Controllers, models, and middleware separated for scalability.  

---

## 🧰 Tech Stack

| Layer | Technology |
|--------|-------------|
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB with Mongoose |
| **Real-time Communication** | Socket.io |
| **Authentication** | JWT (JSON Web Token) |
| **Media Storage** | Cloudinary |
| **Environment Variables** | dotenv |

---

## 📁 Folder Structure

```bash
IntelliChat/
│
├── backend/
│   ├── index.js                # Main server entry point
│   ├── package.json            # Dependencies & scripts
│   ├── package-lock.json
│   │
│   ├── config/
│   │   ├── CloudinaryConfig.js # Cloudinary configuration
│   │   └── dbConnect.js        # MongoDB connection setup
│   │
│   ├── controllers/
│   │   ├── authController.js   # Authentication logic (login, register)
│   │   ├── chatController.js   # Chat creation, message sending/retrieval
│   │   └── statusController.js # Manage user online/offline status
│   │
│   ├── middleware/
│   │   ├── authMiddleware.js   # JWT verification middleware
│   │   └── socketMiddleware.js # Socket.io authentication
│   │
│   ├── models/
│   │   ├── User.js             # User schema/model
│   │   ├── Message.js          # Message schema/model
│   │   ├── Conversation.js     # Conversation (chat) schema/model
│   │   └── Status.js           # User status schema
│   │
│   └── routes/
│       ├── authRoutes.js       # Authentication routes
│       ├── chatRoutes.js       # Chat routes
│       └── statusRoutes.js     # Status routes
│
├── .gitignore
└── README.md


```
### ⚙️ Installation & Setup

Clone the Repository
```

git clone https://github.com/yourusername/IntelliChat.git
cd IntelliChat/backend

```
Install Dependencies
```
npm install

```
Configure Environment Variables

Create a .env file inside the backend/ directory with the following:
```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

# Cloudinary credentials
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

```
Start the Server

Run the application:
```
npm start

```
## 🔌 API Overview
| Method | Endpoint              | Description                          |
| ------ | --------------------- | ------------------------------------ |
| `POST` | `/api/auth/register`  | Register a new user                  |
| `POST` | `/api/auth/login`     | Login an existing user               |
| `GET`  | `/api/chats`          | Fetch all conversations for the user |
| `POST` | `/api/chats`          | Create a new chat                    |
| `GET`  | `/api/status/:userId` | Get user status                      |
| `PUT`  | `/api/status/:userId` | Update user status                   |

## ⚡ Real-time Events (Socket.io)
| Event             | Description                         |
| ----------------- | ----------------------------------- |
| `connection`      | Triggered when a socket connects    |
| `send_message`    | Emits a message to the server       |
| `receive_message` | Broadcasts a message to other users |
| `user_online`     | Triggered when a user connects      |
| `user_offline`    | Triggered when a user disconnects   |

🧩 Available Scripts
### Run server
```
npm start
```

### Run with Nodemon (Development Mode)
```
npm run dev
```

## 📸 Media Management
Uses Cloudinary for image & file storage.
Config file: backend/config/CloudinaryConfig.js
Supports secure uploads and URL-based media access.

## 🧠 Future Enhancements
- 🌐 Add a React.js frontend
- ✅ Implement message read receipts
- 📝 Add typing indicators
- 🔔 Push notifications
- 🤖 Integrate AI chat summarization

## 👨‍💻 Author
Nandan Sharma
- 📍 Data Analyst | Developer | AI Enthusiast
- 🔗 LinkedIn: https://www.linkedin.com/in/nandan-sharma-3b7611284/
- 🐙 GitHub: https://github.com/Nandan616

## 🪪 License
This project is licensed under the MIT License — feel free to use and modify it.

### ⭐ If you found this project helpful, consider giving it a star on GitHub
