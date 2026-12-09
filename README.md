# 🍔 Food Delivery App — MERN + AI Assistant

A full-stack food ordering application built with the **MERN stack** (MongoDB, Express.js, React, Node.js), with an **AI chat endpoint powered by an OpenAI-compatible LLM API**, **Docker Compose** setup, **Jest + Supertest** API tests and a **GitHub Actions CI/CD** pipeline.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-007FFF?style=flat-square&logo=mui&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_SDK-412991?style=flat-square&logo=openai&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## ✨ Features

- 🔐 **User authentication** — sign up / sign in with **bcrypt** password hashing and **JWT**-protected routes
- 🍕 **Food catalogue** — list all food items, view a single item, add new products
- 🛒 **Cart** — add, view and remove items
- ❤️ **Favorites** — save and remove favorite dishes
- 📦 **Orders** — place orders and view order history
- 🤖 **AI chat** — `POST /api/ai/chat` sends a user message to an LLM and returns the reply (client is lazily initialised so the server still runs when no API key is set)
- 🩺 **Health check** — `GET /api/health`
- 🐳 **Dockerised** client and server, wired together with Docker Compose
- ✅ **Automated tests** (Jest + Supertest) and **CI/CD** with GitHub Actions

---

## 🏗️ Project Structure

```
Food-Delivery/
├── client/                 # React app (Redux Toolkit, MUI, React Router, Axios)
├── server/
│   ├── controllers/        # Food & User business logic
│   ├── middleware/         # JWT verification
│   ├── models/             # Mongoose models: Food, User, Orders
│   ├── routes/             # Food.js, User.js, aiRoute.js
│   ├── __tests__/          # Jest + Supertest tests
│   ├── app.js              # Express app (routes, CORS, error handler)
│   ├── index.js            # MongoDB connection + server start (port 8080)
│   └── Dockerfile
├── docker-compose.yml
└── .github/workflows/ci.yml
```

---

## 🔌 API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|:----:|-------------|
| POST | `/api/user/signup` | – | Register a new user |
| POST | `/api/user/signin` | – | Log in and receive a JWT |
| POST / GET / PATCH | `/api/user/cart` | ✅ | Add to / get / remove from cart |
| POST / GET / PATCH | `/api/user/favorite` | ✅ | Add to / get / remove favorites |
| POST / GET | `/api/user/order` | ✅ | Place an order / get orders |
| GET | `/api/food/` | – | List food items |
| GET | `/api/food/:id` | – | Get a food item by id |
| POST | `/api/food/add` | – | Add food products |
| POST | `/api/ai/chat` | – | Chat with the AI assistant (`{ "message": "..." }`) |
| GET | `/api/health` | – | Health check |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- (Optional) Docker & Docker Compose

### Environment variables — `server/.env`
```env
MONGO_DB=<your MongoDB connection string>
JWT=<your JWT secret>
EMERGENT_API_KEY=<LLM API key for the AI chat endpoint>
```

### Run locally
```bash
# Backend (http://localhost:8080)
cd server
npm install
npm start

# Frontend (http://localhost:3000)
cd client
npm install
npm start
```

### Run with Docker
```bash
docker compose up --build
# client → http://localhost:3000   server → http://localhost:8080
```

### Run tests
```bash
cd server
npm test
```

---

## 👨‍💻 Author

**Neeraj Verma** — Software Engineer @ Emergent (YC S24) · Ex-Google SWE Intern
[LinkedIn](https://www.linkedin.com/in/neeraj2000/) · [Portfolio](https://neerajportfol.netlify.app/) · [GitHub](https://github.com/neeraj2019041078)
