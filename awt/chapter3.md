Here we go! ✅ **Unit III – Server-side Framework (MVC + Session + ORM)** with **clear explanations + examples**:

---

# **Unit III: Server-side Framework (MVC + Session + ORM)**

---

## **Q1. What is the purpose of the MVC pattern in web applications? Illustrate the structure using a small Todo app.**

### ✅ **Definition**

* **MVC (Model-View-Controller)** is a design pattern for **separating application concerns**:

  * **Model:** Handles data and database operations.
  * **View:** Manages UI (what user sees).
  * **Controller:** Handles user requests and updates model/view.

---

### ✅ **Benefits**

* Clean separation of concerns.
* Easier to maintain and scale.
* Reusable code.

---

### ✅ **Example: Simple Todo App (Express.js)**

#### **Structure**

```
project/
│
├── models/todoModel.js
├── controllers/todoController.js
├── views/todo.ejs
└── app.js
```

#### **Model (todoModel.js)**

```javascript
const todos = [];

module.exports = {
  getTodos: () => todos,
  addTodo: (task) => todos.push({ task })
};
```

#### **Controller (todoController.js)**

```javascript
const todoModel = require('../models/todoModel');

exports.showTodos = (req, res) => {
  res.render('todo', { todos: todoModel.getTodos() });
};

exports.addTodo = (req, res) => {
  todoModel.addTodo(req.body.task);
  res.redirect('/');
};
```

#### **View (todo.ejs)**

```html
<h1>Todo List</h1>
<ul>
  <% todos.forEach(todo => { %>
    <li><%= todo.task %></li>
  <% }); %>
</ul>
<form method="POST" action="/add">
  <input name="task" required>
  <button>Add</button>
</form>
```

#### **app.js**

```javascript
const express = require('express');
const app = express();
const todoController = require('./controllers/todoController');

app.set('view engine', 'ejs');
app.use(express.urlencoded({ extended: true }));

app.get('/', todoController.showTodos);
app.post('/add', todoController.addTodo);

app.listen(3000, () => console.log('Running on 3000'));
```

---

## **Q2. Describe how session-based authentication works. How are sessions stored and validated in Express?**

### ✅ **How Session-Based Authentication Works**

1. User logs in → Server creates a **session ID**.
2. Session ID stored on **server** (in memory or database).
3. Session ID sent to **browser via cookie**.
4. For every request:

   * Browser sends session ID cookie.
   * Server validates session → Allows or denies access.

---

### ✅ **Implementation in Express.js**

Using `express-session`:

```javascript
const session = require('express-session');
const express = require('express');
const app = express();

app.use(session({
  secret: 'mysecret',
  resave: false,
  saveUninitialized: true,
  cookie: { secure: false } // use true with HTTPS
}));

app.get('/login', (req, res) => {
  req.session.user = 'John';
  res.send('Logged In');
});

app.get('/dashboard', (req, res) => {
  if (req.session.user) res.send(`Welcome ${req.session.user}`);
  else res.send('Please log in');
});

app.listen(3000);
```

✔ **Session stored** in memory (or Redis for production).
✔ **Cookie contains session ID**, not sensitive data.

---

## **Q3. Explain CRUD operations using ORM in a backend framework. Include an example of a create and read query using any ORM.**

### ✅ **What is CRUD?**

* **C**reate → Add new data
* **R**ead → Fetch data
* **U**pdate → Modify data
* **D**elete → Remove data

---

### ✅ **Example using Sequelize ORM**

```javascript
const { Sequelize, DataTypes } = require('sequelize');
const sequelize = new Sequelize('sqlite::memory:');

const User = sequelize.define('User', {
  name: DataTypes.STRING,
  email: DataTypes.STRING
});

// Create
await User.create({ name: 'Alice', email: 'alice@example.com' });

// Read
const users = await User.findAll();
console.log(users);
```

---

## **Q4. What are cookies and sessions in web development? How do they differ in terms of storage, security, and use cases? Explain their relationship and write sample code to set a secure cookie.**

### ✅ **Cookies**

* Stored **on client (browser)**.
* Small data (4KB).
* Used for storing preferences, session ID.

### ✅ **Sessions**

* Stored **on server**.
* Stores actual user data.
* Relies on cookie to store session ID.

---

### ✅ **Differences**

| Feature    | Cookies     | Sessions               |
| ---------- | ----------- | ---------------------- |
| Storage    | Client      | Server                 |
| Security   | Less secure | More secure            |
| Size Limit | 4KB         | Larger (server memory) |

---

### ✅ **Relationship**

* Session uses **cookie to hold session ID**.

---

### ✅ **Set Secure Cookie Example**

```javascript
res.cookie('token', 'abc123', {
  httpOnly: true,   // Prevent JS access
  secure: true,     // HTTPS only
  maxAge: 3600000   // 1 hour
});
```

---

## **Q5. What is an ORM (Object-Relational Mapping)? Why is it used in web application development? Explain its key benefits compared to writing raw SQL queries.**

### ✅ **Definition**

* **ORM** maps **database tables to objects** in code.
* Example: `User` class → `users` table.

---

### ✅ **Benefits**

* No need to write raw SQL.
* Database-agnostic (works with multiple DBs).
* Built-in security (prevents SQL injection).
* Easier to maintain and scale.

---

✅ **Unit III Completed.**
Do you want me to **start Unit IV (Modern Client-side: React, Async, MongoDB)** now? Or **compile Units I–III into a single PDF and give you the download link first**?
