Alright! ✅ Here’s **Unit II – Server-side Concepts (Node.js + Middleware + Auth)** with full, **exam-ready answers (point-wise + code examples)**.

---

# **Unit II: Server-side Concepts (Node.js + Middleware + Auth)**

---

## **Q1. What is middleware in Express.js? Write code to demonstrate a custom logger middleware.**

### ✅ **Definition**

* **Middleware** is a **function in Express.js** that:

  * Has access to **request (req)**, **response (res)**, and **next()** function.
  * Executes **before the final route handler**.
* Used for:

  * Logging
  * Authentication
  * Error handling
  * Parsing request body

---

### ✅ **Custom Logger Middleware Example**

```javascript
const express = require('express');
const app = express();

// Custom Middleware
const logger = (req, res, next) => {
  console.log(`${req.method} ${req.url} at ${new Date().toISOString()}`);
  next(); // Pass control to next middleware/route
};

app.use(logger); // Apply middleware globally

app.get('/', (req, res) => {
  res.send('Home Page');
});

app.listen(3000, () => console.log('Server running on port 3000'));
```

✔ **Output Example** when accessing `/`:

```
GET / at 2025-07-19T14:30:10.123Z
```

---

## **Q2. Describe the role of a package manager like npm/yarn in backend development. List commonly used scripts.**

### ✅ **Role of npm/yarn**

* **npm** (Node Package Manager) and **Yarn**:

  * Manage **dependencies** for Node.js apps.
  * Download, update, and remove packages.
  * Run **scripts** for build, test, and start.

---

### ✅ **Commonly Used npm Scripts**

In `package.json`:

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "jest",
    "build": "webpack --mode production"
  }
}
```

✔ **Usage:**

* `npm start` → Runs production server.
* `npm run dev` → Runs in development mode with auto-restart.
* `npm test` → Runs tests.
* `npm run build` → Builds the project for deployment.

---

## **Q3. Differentiate between authentication and authorization. How can you implement both in a Node.js app?**

### ✅ **Authentication vs Authorization**

| **Feature** | **Authentication**            | **Authorization**                   |
| ----------- | ----------------------------- | ----------------------------------- |
| **What?**   | Verifying **who the user is** | Deciding **what user can access**   |
| **Example** | Login with email & password   | Allowing only admin to delete users |
| **When?**   | First step                    | After authentication                |

---

### ✅ **Implementation in Node.js (Express.js)**

#### **Authentication**

* Common methods:

  * **JWT (JSON Web Token)**
  * **Sessions**
* Example using JWT:

```javascript
const jwt = require('jsonwebtoken');

// Generate Token
const token = jwt.sign({ userId: 1 }, 'secretkey', { expiresIn: '1h' });

// Verify Token Middleware
const verifyToken = (req, res, next) => {
  const token = req.headers['authorization'];
  if (!token) return res.status(403).send('Token required');
  jwt.verify(token, 'secretkey', (err, decoded) => {
    if (err) return res.status(401).send('Invalid Token');
    req.user = decoded;
    next();
  });
};
```

---

#### **Authorization**

* Add **role check** after authentication:

```javascript
const authorizeAdmin = (req, res, next) => {
  if (req.user.role !== 'admin') return res.status(403).send('Access Denied');
  next();
};

// Protected Route
app.delete('/user/:id', verifyToken, authorizeAdmin, (req, res) => {
  res.send('User deleted');
});
```

---

✅ **Unit II Completed.**
Now, do you want me to **start Unit III (MVC + Session + ORM)** or **compile Units I & II into a single clean PDF and share first**?
