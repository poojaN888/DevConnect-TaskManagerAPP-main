# Task Manager App

This is a full-stack Task Manager web application built using the **MERN stack** (MongoDB, Express.js, React, Node.js). The app allows users to create, read, update, and delete (CRUD) tasks in a streamlined and responsive interface. It demonstrates real-world full-stack architecture with frontend/backend separation, RESTful APIs, MongoDB integration, and asynchronous operations.

## 🌟 Features

- Add, update, and delete tasks
- Mark tasks as completed or pending
- Responsive and clean user interface using React
- RESTful API built with Node.js and Express
- MongoDB for storing task data
- Reusable components and API integration
- Frontend and backend hosted in a unified structure

## 🛠️ Tech Stack

**Frontend:**
- React
- Axios (for API calls)
- Tailwind CSS (for styling)

**Backend:**
- Node.js
- Express.js
- MongoDB
- Mongoose (for DB schema)

## 📁 Project Structure

```
task-manager-app/
├── client/             # React frontend
│   ├── public/
│   └── src/
│       ├── components/
│       └── App.jsx
├── server/             # Node backend
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── server.js
├── README.md
└── package.json
```

## 🚀 Getting Started

### Prerequisites
- Node.js and npm
- MongoDB (local or MongoDB Atlas)

### Installation

```bash
git clone https://github.com/yourusername/task-manager-app.git
cd task-manager-app
```

#### Install backend dependencies
```bash
cd server
npm install
```

#### Install frontend dependencies
```bash
cd ../client
npm install
```

### Run the app

#### Start backend server:
```bash
cd server
npm run dev
```

#### Start frontend:
```bash
cd ../client
npm start
```

App will run on:
- Frontend: `http://localhost:3000`
- Backend: `http://localhost:5000`

## 📌 Screenshots

> *You can upload project screenshots here once hosted or locally captured.*

## 🧠 Learning Objectives

- Gain hands-on experience with full-stack app development
- Understand separation of concerns between frontend and backend
- Build secure and scalable REST APIs
- Learn asynchronous JavaScript with Axios and Express

## 📄 License

This project is open-source and free to use.

---

**Built with ❤️ to demonstrate real-world MERN stack application architecture.**
