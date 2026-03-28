# Full Stack Developer Intern Assignment Solution

This repository contains a complete sample solution for the given assignment:
- **Backend:** CodeIgniter 4 + MySQL + JWT Authentication
- **Frontend:** React + Vite + React Router + Axios
- **Database:** MySQL export included

## Features
- Register API
- Login API
- JWT token based authentication
- Protected APIs
- `auth_user` and `teachers` tables with **1:1 relationship**
- Single POST API to insert data into both tables together
- Separate frontend pages for:
  - Register
  - Login
  - Create Teacher
  - Users Table
  - Teachers Table

## Project Structure

```bash
fullstack-intern-assignment/
├── backend/
│   ├── app/
│   │   ├── Config/
│   │   ├── Controllers/
│   │   ├── Filters/
│   │   ├── Models/
│   │   └── Database/SQL/
│   ├── composer.json
│   ├── env.example
│   └── README.md
├── frontend/
│   ├── src/
│   ├── package.json
│   ├── vite.config.js
│   └── README.md
└── README.md
```

---

## 1. Backend Setup

### Requirements
- PHP 8.1+
- Composer
- MySQL 8+

### Steps
```bash
cd backend
composer install
cp env.example .env
php spark serve
```

Update `.env` database credentials:
```env
CI_ENVIRONMENT = development
app.baseURL = 'http://localhost:8080/'

database.default.hostname = localhost
database.default.database = intern_assignment
database.default.username = root
database.default.password = your_password
database.default.DBDriver = MySQLi
database.default.DBPrefix =
database.default.port = 3306

JWT_SECRET = your_super_secret_key_123456
```

### Import Database
Create a database named `intern_assignment`, then import:
```bash
backend/app/Database/SQL/intern_assignment.sql
```

---

## 2. Frontend Setup

### Requirements
- Node.js 18+
- npm

### Steps
```bash
cd frontend
npm install
npm run dev
```

Frontend runs on:
```bash
http://localhost:5173
```

Backend API should run on:
```bash
http://localhost:8080
```

---

## 3. Main API Endpoints

### Public
- `POST /api/register`
- `POST /api/login`

### Protected
- `GET /api/profile`
- `POST /api/teachers`
- `GET /api/users`
- `GET /api/teachers`

### Sample Auth Header
```http
Authorization: Bearer your_jwt_token_here
```

---

## 4. Assignment Mapping
- CodeIgniter application: ✅
- Register/Login APIs: ✅
- Token based authentication: ✅
- MySQL database: ✅
- `auth_user` and `teachers` tables: ✅
- 1-1 relationship: ✅
- Single POST API for both tables: ✅
- React app for auth and datatables: ✅
- Execution steps included: ✅

---

## 5. Notes
- Passwords are hashed using `password_hash()`.
- JWT is used for protected routes.
- `teachers.user_id` is unique, ensuring one teacher record per user.
- UI is clean and simple, and can be further styled if needed.
