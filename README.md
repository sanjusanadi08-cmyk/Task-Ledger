# Task Ledger

A simple full-stack **Task Ledger** application built with **Express.js** and **React (Vite)**.

The backend provides a REST API that stores tasks in memory (no database), and the frontend allows users to create, view, update, and delete tasks.

> **Note:** Data is stored only in memory. Restarting the backend resets all tasks to the default values.

---

# Features

- Create a new task
- View all tasks
- View a task by ID
- Mark tasks as completed or incomplete
- Delete tasks
- REST API using Express
- React frontend using Fetch API
- CORS enabled

---

# Project Structure

```
project/
│
├── backend/
│   ├── index.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

# Technologies Used

### Backend

- Node.js
- Express.js
- CORS

### Frontend

- React
- Vite
- JavaScript
- Fetch API
- CSS

---

# Backend Setup

Go to the backend folder.

```bash
cd backend
```

Install dependencies.

```bash
npm install
```

Start the server.

```bash
node index.js
```

Server runs on

```
http://localhost:3000
```

---

# Frontend Setup

Open another terminal.

```bash
cd frontend
```

Install dependencies.

```bash
npm install
```

Run the React application.

```bash
npm run dev
```

Usually opens at

```
http://localhost:5173
```

---

# REST API

## Get All Tasks

**GET**

```
/tasks
```

Example Response

```json
[
  {
    "id": 1,
    "title": "Learn Express",
    "done": false
  }
]
```

---

## Get Task by ID

**GET**

```
/tasks/:id
```

Example

```
GET /tasks/1
```

---

## Create Task

**POST**

```
/tasks
```

Request Body

```json
{
  "title": "Learn React"
}
```

Response

```json
{
  "id": 3,
  "title": "Learn React",
  "done": false
}
```

---

## Update Task

**PUT**

```
/tasks/:id
```

Example Body

```json
{
  "title": "Learn Node.js",
  "done": true
}
```

---

## Delete Task

**DELETE**

```
/tasks/:id
```

Example

```
DELETE /tasks/3
```

Response

```json
{
  "message": "Task deleted"
}
```

---

# Sample Initial Data

When the server starts, two tasks are available.

```json
[
  {
    "id": 1,
    "title": "Learn Express",
    "done": false
  },
  {
    "id": 2,
    "title": "Build a REST API",
    "done": false
  }
]
```

---

# Frontend Features

- Add new task
- Display task list
- Toggle completed status
- Delete task
- Live task counts
- Error handling
- Simple terminal-style interface

---

# API Endpoints Summary

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/tasks` | Get all tasks |
| GET | `/tasks/:id` | Get one task |
| POST | `/tasks` | Create task |
| PUT | `/tasks/:id` | Update task |
| DELETE | `/tasks/:id` | Delete task |

---

# Notes

- No database is used.
- Tasks are stored in memory.
- Restarting the backend resets all data.
- Backend must be running before starting the frontend.
- Frontend communicates with the backend using Fetch API.

---

# Future Improvements

- SQLite or MongoDB integration
- User authentication
- Search tasks
- Edit task title
- Due dates
- Categories
- Task priority
- Persistent storage

---

# Author

**Task Ledger**

Simple CRUD REST API project using **Express.js** and **React (Vite)**.
