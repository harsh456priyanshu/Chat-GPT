A real-time chat application built with MERN stack + Socket.IO + Vite (React).
It supports authentication, messaging, real-time sockets, and a modern UI.

🚀 Features
🔐 Authentication

User registration & login (JWT-based).

Secure password handling with middleware.

💬 Chat System

Create & join chats.

Send and receive messages in real-time.

Message storage with MongoDB.

⚡ Real-time Communication

Socket.IO for instant message delivery.

Online/offline user tracking.

🎨 Frontend

Built with React + Vite.

Clean and responsive UI.

State management with Redux Toolkit.

Dark/light theme toggle.

🛠 Backend

Express.js REST APIs.

MongoDB models for users, chats, and messages.

Middleware for authentication & error handling.

Service layer for clean code structure.

📂 Project Structure
├── Backend
│   ├── src
│   │   ├── controllers     # Request handling logic
│   │   ├── db              # Database connection
│   │   ├── middleware      # JWT auth & other middlewares
│   │   ├── models          # Mongoose models (User, Chat, Message)
│   │   ├── routes          # API routes (auth, chat)
│   │   ├── services        # Business logic
│   │   ├── sockets         # Socket.IO server setup
│   │   └── app.js          # Express app entry
│   ├── server.js           # Main backend entry point
│   └── .env                # Environment variables
│
├── Frontend
│   ├── src
│   │   ├── assets          # Images & static assets
│   │   ├── components      # Reusable UI components
│   │   ├── pages           # App pages (Home, Login, Register, Chat)
│   │   ├── store           # Redux store
│   │   ├── styles          # CSS styles
│   │   ├── App.jsx         # Main React component
│   │   ├── AppRoutes.jsx   # Routes config
│   │   └── main.jsx        # Entry file
│   └── vite.config.js      # Vite config
│
├── README.md
└── package.json

⚙️ Installation & Setup
1️⃣ Clone the repository
git clone https://github.com/harsh456priyanshu/Chat-GPT.git
cd Chat-GPT

2️⃣ Backend Setup
cd Backend
npm install


Create a .env file in Backend/:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret


Run backend:

npm start

3️⃣ Frontend Setup
cd Frontend
npm install


Start development server:

npm run dev


Frontend → http://localhost:5173

Backend → http://localhost:5000

🧩 Tech Stack

Frontend
⚛️ React (Vite) • 🎨 CSS  • 🟣 Redux Toolkit

Backend
🟩 Node.js • ⚡ Express.js • 🍃 MongoDB • 🔒 JWT Auth • ⚫ Socket.IO

🎥 Preview Demo

📌 Add your screenshots or a demo video here:

or upload a demo GIF of the chat in action here 🎬

🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss.

📜 License

This project is licensed under the MIT License.
