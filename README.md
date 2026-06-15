# 🔐 Secure User Authentication System

A full-stack authentication application built using React, Node.js, Express.js, MongoDB Atlas, JWT, and bcrypt. This project demonstrates secure user registration, login authentication, password encryption, and protected routes using JSON Web Tokens (JWT).

Developed as part of the **Prodigy InfoTech Full Stack Web Development Internship (PRODIGY_FS_01)**.

---

## 📌 Project Overview

This application provides a complete user authentication workflow where users can:

- Create a new account
- Log in with valid credentials
- Store passwords securely using bcrypt hashing
- Receive a JWT token after successful login
- Access protected routes only when authenticated
- Retrieve user profile information securely
- Log out and clear authentication data

The system follows modern authentication practices and demonstrates backend API development, database integration, and frontend authentication flow.

---

## 🚀 Features

### User Registration
- Register new users
- Validate user input
- Prevent duplicate accounts
- Hash passwords before storing them in the database

### User Login
- Authenticate users using email and password
- Compare encrypted passwords using bcrypt
- Generate JWT tokens upon successful login

### Protected Routes
- Verify JWT tokens
- Restrict unauthorized access
- Fetch authenticated user profile information

### Security
- Password hashing using bcrypt
- JWT-based authentication
- Environment variables for sensitive credentials
- Protected API endpoints

---

## 🛠️ Tech Stack

### Frontend
- React.js
- React Router DOM
- Axios
- Vite

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose ODM

### Authentication & Security
- JSON Web Token (JWT)
- bcryptjs

### Development Tools
- Git
- GitHub
- Postman
- VS Code

---

## 📂 Project Structure

```text
PRODIGY_FS_01
│
├── client
│   ├── src
│   │   ├── pages
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   └── Profile.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   └── package.json
│
├── server
│   ├── controllers
│   │   └── authController.js
│   │
│   ├── middleware
│   │   └── authMiddleware.js
│   │
│   ├── models
│   │   └── User.js
│   │
│   ├── routes
│   │   └── authRoutes.js
│   │
│   ├── .env
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

## 🔄 Authentication Flow

1. User registers using name, email, and password.
2. Password is hashed using bcrypt before storing in MongoDB.
3. User logs in with credentials.
4. Server validates credentials.
5. JWT token is generated and returned.
6. Frontend stores token in localStorage.
7. Token is sent in Authorization headers.
8. Protected routes verify the token.
9. User profile data is returned only if authenticated.

---

## 📡 API Endpoints

### Register User

```http
POST /api/auth/register
```

Request Body:

```json
{
  "name": "Akash",
  "email": "akash@gmail.com",
  "password": "123456"
}
```

---

### Login User

```http
POST /api/auth/login
```

Request Body:

```json
{
  "email": "akash@gmail.com",
  "password": "123456"
}
```

Response:

```json
{
  "message": "Login successful",
  "token": "JWT_TOKEN"
}
```

---

### Get User Profile

```http
GET /api/auth/profile
```

Headers:

```http
Authorization: Bearer JWT_TOKEN
```

---

## ⚙️ Installation & Setup

### Clone Repository

```bash
git clone https://github.com/fredrickandrew72-coder/PRODIGY_FS_01.git
```

---

### Backend Setup

```bash
cd server
npm install
```

Create a `.env` file:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Start backend:

```bash
npm start
```

---

### Frontend Setup

```bash
cd client
npm install
npm run dev
```

Frontend:

```text
http://localhost:5173
```

Backend:

```text
http://localhost:5000
```

---

## 🧪 Testing

The API was tested using:

- Postman
- Browser-based frontend forms
- MongoDB Atlas database verification

Tested scenarios:

- Successful Registration
- Duplicate User Registration
- Successful Login
- Invalid Login Credentials
- Protected Route Access
- Unauthorized Access

---

## 📸 Screenshots

Add screenshots of:

- Registration Page
- Login Page
- Profile Page
- MongoDB Atlas Collection
- Postman API Testing

Example:

```md
![Login Page](screenshots/login.png)
![Profile Page](screenshots/profile.png)
```

---

## 🔒 Security Measures

- Passwords are hashed using bcrypt with salt rounds.
- JWT tokens are used for authentication.
- Protected routes require valid authorization headers.
- Sensitive credentials are stored in environment variables.
- User passwords are never exposed in API responses.

---

## 🎯 Learning Outcomes

Through this project, I gained hands-on experience with:

- REST API Development
- JWT Authentication
- Password Hashing
- MongoDB Atlas Integration
- React Frontend Development
- Protected Routes
- Backend Security Best Practices
- Full Stack Application Development

---

## 👨‍💻 Author

**Fredrick Andrew A**

Full Stack Web Development Intern  
Prodigy InfoTech

GitHub:
https://github.com/fredrickandrew72-coder

---

## 📄 License

This project is developed for educational and internship purposes.
