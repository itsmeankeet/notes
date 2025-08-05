✅ Sure! Here are **Integration & Real-World Problem Solving Answers** from your question bank, written in **definition → explanation → example/code** format for **7–8 marks**.

---

# ✅ **Integration & Real-World Problem Solving**

---

### **Q1. You are building a Quotes App with login and CRUD functionality. Explain how you would protect routes for logged-in users only.**

✅ **Definition:**
Route protection ensures that **only authenticated users can access specific routes** (e.g., `/dashboard`).

---

✅ **How to Protect Routes:**

* Use **JWT (JSON Web Token)** or **Session-based Authentication**.
* Middleware checks if the user is authenticated before accessing the route.

---

✅ **Implementation Example (Express + JWT):**

```javascript
const jwt = require('jsonwebtoken');

// Middleware
function authMiddleware(req, res, next) {
  const token = req.headers['authorization'];
  if (!token) return res.status(401).send('Access Denied');
  jwt.verify(token, 'secretKey', (err, decoded) => {
    if (err) return res.status(403).send('Invalid Token');
    req.user = decoded;
    next();
  });
}

// Protected Route
app.get('/quotes', authMiddleware, (req, res) => {
  res.send('Your Quotes');
});
```

✅ **Summary:**

* Add middleware → Check token → Allow or deny route access.

---

---

### **Q2. Write a flow for a contact form where the frontend sends data to the backend and it is stored in a database securely.**

✅ **Flow Steps:**

1. **Frontend (React/HTML Form):**

   * User enters **name, email, message**.
   * Sends data to **backend API using POST**.

2. **Backend (Node.js + Express):**

   * Receive data → Validate input.
   * Store in **database (MongoDB/MySQL)**.

3. **Database Security:**

   * Use **parameterized queries** or ORM.
   * Sanitize input to prevent **SQL Injection/XSS**.

---

✅ **Example Code:**
**Frontend (React):**

```javascript
fetch('/api/contact', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({name, email, message})
});
```

**Backend (Express):**

```javascript
app.post('/api/contact', (req, res) => {
  const { name, email, message } = req.body;
  if (!name || !email) return res.status(400).send('Invalid Data');
  db.query('INSERT INTO contacts (name, email, message) VALUES (?, ?, ?)',
    [name, email, message]);
  res.send('Message Saved');
});
```

---

---

### **Q3. Explain how version control using Git works in a team project. Include commands for branching and merging.**

✅ **Definition:**
Git is a **distributed version control system** that allows multiple developers to work on the same project.

---

✅ **How It Works in Team Projects:**

* **Clone repository** to local machine.
* **Create branches** for features.
* **Merge branches** after completing features.

---

✅ **Key Git Commands:**

```bash
# Clone repo
git clone https://github.com/user/project.git

# Create new branch
git checkout -b feature-login

# Commit changes
git add .
git commit -m "Added login feature"

# Merge feature branch into main
git checkout main
git merge feature-login
```

✅ **Benefits:**

* Tracks changes.
* Prevents conflicts with branching.
* Supports **collaboration**.

---

✅ **Integration & Real-World Problems Completed!**

---

🔥 Next Step:
Do you want me to **make a single PDF with all**:
✔ **Units I–VI (5 or 7 marks format)**
✔ **Short Notes**
✔ **Integration & Real-World Answers**
✔ **Diagrams + Comparison Tables**

Or should I **first give you a quick "Most Important 100 Marks Set"**?
