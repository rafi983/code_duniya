# Code Duniya

_A Concept LMS Platform Project powered by the MERN stack_

#### _Developed by Rafi Irfan Zaman

---

![Homepage Screenshot](./home.png)

## 🚀 Overview

Welcome to **Code Duniya**, an ambitious learning-management-system (LMS) platform built using modern web technologies:

- **Frontend**: Next JS + Tailwind CSS + ShadCN + Axios
- **Backend**: Node.js + Express + MongoDB (via Mongoose)
- **Additional features**: JWT authentication, bcrypt password hashing, file uploads (Multer), email notifications (Nodemailer), SSL Commerz payment gateway, multi-device & IP tracking with cors / cookie-parser

This project is designed to serve both _admin_ and _user_ roles:

- Users can enroll, view courses, take quizzes or modules, track progress
- Admins can upload new content, manage users, monitor payments, and oversee the system

---

## 🧰 Tech Stack

### Backend:

- Express JS – REST API & server framework
- CORS – Handling cross-origin requests
- cookie-parser – Cookie management
- JWT – Access & refresh tokens for authentication
- MongoDB + Mongoose – Document-database for storing users, courses, quizzes
- Bcrypt – Secure password hashing
- Nodemailer – Email sending (welcome emails, password resets, etc)
- Multer – File upload (course material, media)
- SSL Commerz – Payment gateway integration

### Frontend (Admin + Main Site):

- React JS – UI library
- Tailwind CSS – Utility-first styling
- ShadCN – UI component toolkit
- Axios – HTTP requests to backend

---

## 📐 Database Architecture

Here’s a schematic of the main collections and their relationships:

![Database Architecture](schema.png)
_(See image above for the schema: users, courses, quizzes, attempts, payments, etc.)_

---

## ✅ Features & Highlights

- Role-based authentication (User vs Admin)
- Secure storage of passwords & tokens
- Upload and serve course content and media
- Payment gateway for monetized courses
- Responsive UI with Tailwind + React components
- Modular backend with REST endpoints for users, courses, quizzes, payments
- Tracking user device/IP for additional security

---

## 🎯 Getting Started

### Prerequisites

- Node.js ≥ 14.x
- MongoDB (local or Atlas)
- SSL Commerz account (for payments)
- React environment (create-react-app or Vite)

### Installation

```bash
# Clone the repository
git clone https://github.com/rafi983/code_duniya.git
cd code_duniya

# Set up server
cd server
npm install
cp .env.example .env
# fill in your env variables: MONGO_URI, JWT_SECRET, SSL_COMMERZ_KEYS, etc.

# Set up client
cd ../client
npm install


# Run The Project (Must need a bash terminal like git bash or any bash shell)
cd ..
./script.sh
```

### Usage

- Visit `http://localhost:3000` (or the client port) for frontend
- API endpoints available under `http://localhost:5000/api/…` (or your server port)
- Login as admin to upload courses, manage users, view payments
- Students can register, enroll in courses, take quizzes and track progress

---

## 📝 Roadmap / To-Do

- [ ] Add video streaming for course content
- [ ] Implement quiz timer + auto-submission
- [ ] Course recommendations (based on user progress)
- [ ] Mobile-friendly UI or a companion React Native app
- [ ] Admin dashboard analytics (enrollments, revenue, course completion)
- [ ] Optimize performance: server side rendering, caching, lazy loading

---

## 👥 Contributing

Thanks for your interest in contributing! Here’s how you can help:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request and describe your changes

Please ensure you follow the existing code style and add tests where applicable.

---

## 🧑‍💻 About the Author

**Rafi Irfan Zaman** — MERN-Stack Developer
If you like this project or find it useful, feel free to give it a ⭐.
Follow my work and check out other projects!

