# 🔐 Auth App

A modern full-stack authentication system built using **React, TypeScript, Spring Boot, JWT, OAuth2, and Tailwind CSS**.

This application provides secure authentication with support for:

- Traditional Email & Password Login
- Google OAuth2 Authentication
- GitHub OAuth2 Authentication
- JWT Access & Refresh Tokens
- Protected Routes
- Role-Based Authorization
- Modern Responsive Dashboard UI

---

# 🚀 Live Demo

## Frontend
https://your-frontend-url.vercel.app

## Backend API
https://your-backend-url.onrender.com

---

# ✨ Features

- 🔑 JWT Authentication
- 🔄 Access & Refresh Token System
- 🌐 Google OAuth2 Login
- 🐙 GitHub OAuth2 Login
- 🛡️ Protected Routes
- 👤 User Profile Dashboard
- 🎭 Role-Based Access Control (ADMIN / USER)
- 🌙 Dark / Light Theme Toggle
- ⚡ Axios Interceptors for Auto Token Refresh
- 💾 Persistent Login using Zustand
- 📱 Fully Responsive UI
- 🎨 Modern UI with Tailwind CSS & ShadCN

---

# 🛠️ Tech Stack

## Frontend
- React
- TypeScript
- Tailwind CSS
- ShadCN UI
- Zustand
- Axios
- React Router DOM
- Lucide React

## Backend
- Spring Boot
- Spring Security
- JWT Authentication
- OAuth2 Client
- Hibernate / JPA
- MySQL

## Deployment
- Frontend → Vercel
- Backend → Render
- Database → Aiven

---

# ⚙️ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

---

## 2️⃣ Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Frontend will run on:

```bash
http://localhost:5173
```

---

## 3️⃣ Backend Setup

```bash
cd backend

mvn spring-boot:run
```

Backend will run on:

```bash
http://localhost:8083
```

---

# 🔑 Environment Variables

## Frontend `.env`

```env
VITE_API_BASE_URL=http://localhost:8083/api/v1
```

---

## Backend `application.properties`

```properties
# Database
spring.datasource.url=
spring.datasource.username=
spring.datasource.password=

# JWT
jwt.secret=

# Google OAuth
spring.security.oauth2.client.registration.google.client-id=
spring.security.oauth2.client.registration.google.client-secret=

# GitHub OAuth
spring.security.oauth2.client.registration.github.client-id=
spring.security.oauth2.client.registration.github.client-secret=
```

---

# 🔐 Authentication Flow

## Login Flow

1. User logs in using Email/Password or OAuth2 provider
2. Spring Security authenticates the request
3. Backend generates:
   - Access Token
   - Refresh Token
4. Access Token is stored in frontend state
5. Refresh Token is stored securely in HTTP-only cookies
6. Protected routes validate user authentication
7. Axios interceptor automatically refreshes expired access tokens

---

# 📂 Project Structure

```bash
frontend/
│
├── src/
│   ├── auth/
│   ├── components/
│   ├── config/
│   ├── models/
│   ├── pages/
│   ├── services/
│   └── lib/
│
└── public/

backend/
│
├── controller/
├── service/
├── repository/
├── security/
├── entity/
├── dto/
└── config/
```

---

# 🎯 Core Functionalities

## 🔑 JWT Authentication
Secure authentication using Access & Refresh Tokens.

## 🌐 OAuth2 Integration
Login using Google and GitHub accounts.

## 🛡️ Protected Routes
Authenticated users can access protected dashboard pages.

## 🎭 Role-Based Authorization
Different dashboard access based on user roles.

## 🔄 Auto Token Refresh
Axios interceptors automatically refresh expired JWT tokens.

---

# 🌟 Future Improvements

- Forgot Password Functionality
- Email Verification
- Profile Editing
- Admin Dashboard
- User Activity Logs
- Session Management
- Two-Factor Authentication (2FA)

---

# 👨‍💻 Author

## Shubham Gopale

- Java Full Stack Developer
- MCA Student
- Spring Boot & React Enthusiast

---

# 📄 License

This project is developed for learning, portfolio, and educational purposes.
