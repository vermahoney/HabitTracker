# 🚀 Habit Tracker Application

### Build Better Habits, Track Your Progress, Achieve Your Goals

A full-stack habit tracking application that helps users create, manage, and monitor daily habits through an intuitive dashboard and visual analytics. The platform provides real-time habit tracking, progress visualization, and secure user authentication to help users stay consistent and productive.

---

## 📖 Overview

Habit Tracker is designed to help users develop and maintain positive habits by providing a simple yet powerful system for tracking daily activities. Users can create habits, mark them as completed, monitor their progress, and visualize performance trends through interactive charts.

The application combines a modern React frontend with a secure Node.js backend and MongoDB database, delivering a seamless user experience across desktop and mobile devices.

---

## ✨ Features

### ✅ Habit Management

* Create new habits
* Edit existing habits
* Delete habits
* Organize daily activities efficiently

### 📊 Progress Visualization

* Interactive charts powered by Chart.js
* Track daily habit completion rates
* Visual representation of productivity trends
* Performance insights over time

### 🔐 Secure Authentication

* User Registration & Login
* JWT-based authentication
* Protected routes and secure access
* Session management

### 📱 Responsive Design

* Mobile-friendly interface
* Tablet and desktop optimization
* Clean and intuitive user experience

### ⚡ Real-Time Updates

* Instant habit status updates
* Dynamic UI rendering
* Smooth user interactions

---

## 🛠 Tech Stack

### Frontend

* React.js
* Tailwind CSS
* Chart.js
* React ChartJS 2
* Axios

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose

### Authentication

* JSON Web Tokens (JWT)

---

## 🏗 System Architecture

```text
Habit Tracker
│
├── Authentication Module
│   ├── User Registration
│   ├── User Login
│   └── JWT Authorization
│
├── Habit Management
│   ├── Create Habit
│   ├── Update Habit
│   ├── Delete Habit
│   └── Toggle Completion
│
├── Analytics Dashboard
│   ├── Progress Charts
│   ├── Completion Statistics
│   └── Daily Tracking
│
└── Database
    ├── User Data
    └── Habit Records
```

---

## 📸 Screenshots

### Dashboard

<img width="100%" alt="Dashboard Screenshot" src="YOUR_SCREENSHOT_URL">

### Habit Tracking

<img width="100%" alt="Habit Tracking Screenshot" src="YOUR_SCREENSHOT_URL">

### Analytics & Charts

<img width="100%" alt="Analytics Screenshot" src="YOUR_SCREENSHOT_URL">

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/habit-tracker.git

cd habit-tracker
```

### Install Backend Dependencies

```bash
cd backend
npm install
```

### Install Frontend Dependencies

```bash
cd ../frontend
npm install
```

---

## 🔑 Environment Variables

Create a `.env` file inside the backend directory:

```env
MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

PORT=5000
```

---

## ▶️ Running the Application

### Start Backend Server

```bash
cd backend
npm run server
```

Backend runs on:

```text
http://localhost:5000
```

### Start Frontend Application

```bash
cd frontend
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

---

## 📡 API Endpoints

### Habit APIs

| Method | Endpoint        | Description    |
| ------ | --------------- | -------------- |
| GET    | /api/habits     | Get all habits |
| POST   | /api/habits     | Create a habit |
| PUT    | /api/habits/:id | Update a habit |
| DELETE | /api/habits/:id | Delete a habit |

### Authentication APIs

| Method | Endpoint         | Description     |
| ------ | ---------------- | --------------- |
| POST   | /api/auth/signup | Register a user |
| POST   | /api/auth/login  | Login a user    |

---

## 🎯 Future Enhancements

* Habit Categories
* Weekly & Monthly Reports
* Streak Tracking
* Reminder Notifications
* Dark Mode Support
* Social Habit Sharing
* Goal Achievement Analytics

---

## 📊 Project Highlights

✅ Full Stack MERN Architecture

✅ JWT Authentication

✅ Interactive Data Visualization

✅ Responsive User Interface

✅ RESTful API Design

✅ Secure User Management

✅ Modern React Development Practices

---

## 👨‍💻 Author

### Himanshu Verma

Full Stack Developer | MERN Stack Developer | Data Analytics Enthusiast

**Skills:** React.js • Node.js • Express.js • MongoDB • JavaScript • Tailwind CSS

---

### ⭐ If you found this project useful, consider giving it a star on GitHub!




