# Campus Connect

A MERN-stack web platform built to help students on a campus connect, communicate, and engage with campus community activities in one place.

> **Note:** This README is a starting template based on what's known about the project (MERN stack, campus community focus). Fill in the bracketed `[ ]` sections with your actual feature list, screenshots, and setup steps before pushing — a specific, accurate README will do far more for recruiters than a generic one.

---

## 🚀 Tech Stack

- **MongoDB** — database
- **Express.js** — backend framework / REST API layer
- **React.js** — frontend UI
- **Node.js** — backend runtime

## ✨ Features

- [ ] e.g. User authentication (sign up / login)
- [ ] e.g. Campus community feed / posts
- [ ] e.g. Event listings or announcements
- [ ] e.g. Profile management
- [ ] *(Replace with your actual feature list)*


## 🛠️ Getting Started

### Prerequisites

- Node.js (v16+ recommended)
- npm or yarn
- MongoDB (local instance or MongoDB Atlas connection string)

### Installation

```bash
# Clone the repository
git clone https://github.com/purushottamkudale/Campus-Connect.git
cd Campus-Connect

# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
```

### Environment Variables

Create a `.env` file in the `server` directory:

```
MONGO_URI=your_mongodb_connection_string
PORT=5000
JWT_SECRET=your_jwt_secret
```

### Running the App

```bash
# Start backend (from /server)
npm start

# Start frontend (from /client, in a separate terminal)
npm start
```

The app should now be running at `http://localhost:3000` (frontend) with the API on `http://localhost:5000` (backend) — adjust ports to match your actual project structure.

## 📁 Project Structure

```
Campus-Connect/
├── client/          # React frontend
├── server/          # Express + Node backend
│   ├── models/      # MongoDB schemas
│   ├── routes/      # API routes
│   └── controllers/ # Route logic
└── README.md
```

*(Update this to reflect your actual folder structure.)*

## 🤝 Contributing

This is a personal/academic project, but suggestions and feedback are welcome — feel free to open an issue.

## 📬 Contact

**Purushottam Kudale**
📧 purushottamkudale0@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/purushottam-kudale-0655492a2/)
