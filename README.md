# TASK-MANAGEMENT-APPLICATION-
# Project structure 
Task-Management-App/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── style.css
│   └── app.js
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── database/
│   └── task_manager.sql
│
└── README.md

# File 1: frontend/index.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Task Management App</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h1>Task Management Application</h1>
    <p>Manage your tasks efficiently and stay productive.</p>

    <div class="buttons">
        <a href="login.html"><button>Login</button></a>
        <a href="register.html"><button>Register</button></a>
    </div>
</div>

</body>
</html>

# File 2: frontend/style.css
body{
    font-family: Arial, sans-serif;
    background:#f4f4f4;
    margin:0;
    padding:0;
}

.container{
    width:80%;
    margin:auto;
    text-align:center;
    padding-top:100px;
}

button{
    padding:10px 20px;
    margin:10px;
    background:#007bff;
    color:white;
    border:none;
    border-radius:5px;
    cursor:pointer;
}

button:hover{
    background:#0056b3;
}

# Update style.css
input{
    width:250px;
    padding:10px;
    border:1px solid #ccc;
    border-radius:5px;
}

# File 3:frontend/login.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Login</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h2>Login</h2>

    <form>
        <input type="email" placeholder="Email" required><br><br>

        <input type="password" placeholder="Password" required><br><br>

        <button type="submit">Login</button>
    </form>

    <p>
        Don't have an account?
        <a href="register.html">Register</a>
    </p>
</div>

</body>
</html>

# File 4: frontend/register.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Register</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h2>Create Account</h2>

    <form>
        <input type="text" placeholder="Full Name" required><br><br>

        <input type="email" placeholder="Email" required><br><br>

        <input type="password" placeholder="Password" required><br><br>

        <button type="submit">Register</button>
    </form>

    <p>
        Already have an account?
        <a href="login.html">Login</a>
    </p>
</div>

</body>
</html>

# File 5:frontend/dashboard.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dashboard</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">

    <h1>Task Dashboard</h1>

    <div class="stats">
        <div class="card">
            <h3>Total Tasks</h3>
            <p>10</p>
        </div>

        <div class="card">
            <h3>Completed</h3>
            <p>5</p>
        </div>

        <div class="card">
            <h3>Pending</h3>
            <p>3</p>
        </div>

        <div class="card">
            <h3>In Progress</h3>
            <p>2</p>
        </div>
    </div>

    <h2>Add New Task</h2>

    <form>
        <input type="text" placeholder="Task Title" required><br><br>

        <textarea placeholder="Task Description"></textarea><br><br>

        <select>
            <option>Low</option>
            <option>Medium</option>
            <option>High</option>
        </select><br><br>

        <button type="submit">Add Task</button>
    </form>

    <h2>Task List</h2>

    <table border="1" width="100%">
        <tr>
            <th>Title</th>
            <th>Priority</th>
            <th>Status</th>
            <th>Action</th>
        </tr>

        <tr>
            <td>Complete Assignment</td>
            <td>High</td>
            <td>Pending</td>
            <td>
                <button>Edit</button>
                <button>Delete</button>
            </td>
        </tr>

    </table>

</div>

</body>
</html>

# Add this to style.css
.stats{
    display:flex;
    justify-content:center;
    gap:20px;
    margin:20px 0;
    flex-wrap:wrap;
}

.card{
    background:white;
    padding:20px;
    width:180px;
    border-radius:10px;
    box-shadow:0px 2px 5px rgba(0,0,0,0.2);
}

textarea{
    width:250px;
    height:80px;
    padding:10px;
}

select{
    width:270px;
    padding:10px;
}

table{
    margin-top:20px;
    background:white;
}

th,td{
    padding:10px;
}

# File 6: backend/server.js
const express = require("express");
const mysql = require("mysql2");
const cors = require("cors");

const app = express();

app.use(cors());
app.use(express.json());

const db = mysql.createConnection({
    host: "localhost",
    user: "root",
    password: "",
    database: "task_manager"
});

db.connect((err) => {
    if (err) {
        console.log("Database Connection Failed");
    } else {
        console.log("Database Connected");
    }
});

// Get All Tasks
app.get("/tasks", (req, res) => {
    db.query("SELECT * FROM tasks", (err, result) => {
        if (err) throw err;
        res.json(result);
    });
});

// Add Task
app.post("/tasks", (req, res) => {
    const { title, description, priority, status } = req.body;

    db.query(
        "INSERT INTO tasks(title, description, priority, status) VALUES (?, ?, ?, ?)",
        [title, description, priority, status],
        (err, result) => {
            if (err) throw err;
            res.json({ message: "Task Added Successfully" });
        }
    );
});

// Delete Task
app.delete("/tasks/:id", (req, res) => {
    db.query(
        "DELETE FROM tasks WHERE id=?",
        [req.params.id],
        (err, result) => {
            if (err) throw err;
            res.json({ message: "Task Deleted" });
        }
    );
});

app.listen(5000, () => {
    console.log("Server Running on Port 5000");
});
# File 7: backend/package.json
{
  "name": "task-management-app",
  "version": "1.0.0",
  "description": "Task Management Application",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^4.18.2",
    "mysql2": "^3.11.0"
  }
}
# File 8: database/task_manager.sql
CREATE DATABASE task_manager;

USE task_manager;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE tasks (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    priority ENUM('Low','Medium','High') DEFAULT 'Medium',
    status ENUM('Pending','In Progress','Completed') DEFAULT 'Pending',
    due_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

# File 9: frontend/app.js
document.addEventListener("DOMContentLoaded", () => {
    console.log("Task Management App Loaded");

    const taskForm = document.querySelector("form");

    if(taskForm){
        taskForm.addEventListener("submit", (e) => {
            e.preventDefault();

            alert("Task Added Successfully!");
        });
    }
});

# File 10: README.md
# Task Management Application

## Project Description
A Full Stack Task Management Application built using HTML, CSS, JavaScript, Node.js, Express.js and MySQL.

## Features

- User Registration
- User Login
- Task Creation
- Task Update
- Task Deletion
- Task Tracking
- Dashboard Statistics
- Responsive Design
- REST API Integration

## Technology Stack

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MySQL

## Installation

1. Install Node.js
2. Install MySQL
3. Run task_manager.sql
4. Run:

npm install

5. Start server:

node server.js

## Author

Braj Kishor Das
