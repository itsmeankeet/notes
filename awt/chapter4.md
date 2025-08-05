Great! ✅ I’ll now give **Unit IV (Modern Client-side)** in **full 7–8 marks format** for each question:

---

# ✅ **Unit IV: Modern Client-side (JS, React, Async, MongoDB)**

---

## **Q1. What is ES6 and how did it evolve from earlier JavaScript versions? Explain its significance in modern web development. Demonstrate any three key ES6 features with code examples.**

### ✅ **Definition**

ES6 (ECMAScript 2015) is the 6th edition of JavaScript, introducing modern features like block-scoped variables, arrow functions, and classes for cleaner and efficient coding.

---

### ✅ **Significance**

* Reduces boilerplate code.
* Improves **readability and maintainability**.
* Enables **modular development**.
* Essential for **modern frameworks like React, Angular**.

---

### ✅ **Key Features (with Examples)**

#### 1. **let and const** (Block Scoped Variables)

```javascript
let age = 25;  // can change
const PI = 3.14; // cannot change
```

#### 2. **Arrow Functions**

```javascript
const add = (a, b) => a + b;
```

#### 3. **Template Literals**

```javascript
let name = 'Alice';
console.log(`Hello, ${name}!`);
```

---

## **Q2. What is React and why is it widely used in modern web development?**

### ✅ **Definition**

React is an open-source JavaScript **library** for building user interfaces using a **component-based architecture**.

---

### ✅ **Why Widely Used**

* **Virtual DOM** → Faster rendering.
* **Reusable Components** → Reduces development time.
* **Unidirectional Data Flow** → Easier debugging.
* Large ecosystem and **community support**.

---

## **Q3. What is useEffect in React? Write a component that fetches data from an API and handles loading and error states.**

### ✅ **Definition**

`useEffect` is a React Hook used to perform **side effects** like fetching data, updating the DOM, or setting timers in functional components.

---

### ✅ **Example**

```javascript
import React, { useEffect, useState } from 'react';

function Users() {
  const [data, setData] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then(res => res.json())
      .then(data => { setData(data); setLoading(false); })
      .catch(err => { setError(err.message); setLoading(false); });
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return <ul>{data.map(user => <li key={user.id}>{user.name}</li>)}</ul>;
}
```

---

## **Q4. Explain the difference between var, let, and const in JavaScript. Use examples to explain scope.**

### ✅ **Definition**

* **var:** Function-scoped, can be redeclared.
* **let:** Block-scoped, can be reassigned.
* **const:** Block-scoped, cannot be reassigned.

---

### ✅ **Example**

```javascript
{
  var x = 10;  // accessible outside
  let y = 20;  // block scope
  const z = 30; // block scope
}
console.log(x); // 10
console.log(y); // Error
```

---

## **Q5. Compare callback, promise, and async/await. Write a code snippet that uses each.**

### ✅ **Definitions**

* **Callback:** Function passed into another function for async operations.
* **Promise:** Object representing future completion or failure.
* **async/await:** Cleaner syntax for promises.

---

### ✅ **Example**

```javascript
// Callback
setTimeout(() => console.log('Callback Done'), 1000);

// Promise
fetch('api').then(res => res.json()).then(data => console.log(data));

// Async/Await
async function getData() {
  const res = await fetch('api');
  const data = await res.json();
  console.log(data);
}
```

---

## **Q6. Explain React component props and state. Create a simple form component using both.**

### ✅ **Definitions**

* **Props:** Read-only data passed from parent to child.
* **State:** Local data inside component, can change dynamically.

---

### ✅ **Example**

```javascript
function Form({ title }) {
  const [name, setName] = React.useState('');

  const handleSubmit = e => {
    e.preventDefault();
    alert(`Hello, ${name}`);
  };

  return (
    <div>
      <h2>{title}</h2>
      <form onSubmit={handleSubmit}>
        <input value={name} onChange={e => setName(e.target.value)} />
        <button type="submit">Submit</button>
      </form>
    </div>
  );
}
```

---

## **Q7. What type of database is MongoDB? How does it differ from traditional relational databases (SQL)?**

### ✅ **Definition**

MongoDB is a **NoSQL document-oriented database** that stores data as JSON-like documents.

---

### ✅ **Difference Table**

| Feature        | MongoDB    | SQL      |
| -------------- | ---------- | -------- |
| Structure      | Document   | Table    |
| Schema         | Dynamic    | Fixed    |
| Query Language | BSON       | SQL      |
| Scalability    | Horizontal | Vertical |

---

## **Q8. Explain key MongoDB concepts such as collections, documents, and aggregation pipelines. What is the difference between embedding and referencing data? When should each be used?**

### ✅ **Definitions**

* **Collection:** Group of documents (like a table).
* **Document:** JSON-like record.
* **Aggregation Pipeline:** Process data in stages.

---

### ✅ **Embedding vs Referencing**

* **Embedding:** Related data in same document (fast reads).
* **Referencing:** Related data via `_id` (normalization).

**Use:**

* Embedding for small related data (e.g., user + address).
* Referencing for large related data (e.g., user + many orders).

---

## **Q9. How can MongoDB queries be optimized for performance? Explain indexing, the ESR rule, and the concept of sharding.**

### ✅ **Definitions**

* **Indexing:** Creates fast lookup path.
* **ESR Rule:** Index should support Equality → Sort → Range queries.
* **Sharding:** Horizontal partitioning for large datasets.

---

✅ **Unit IV (Complete with definitions and examples) – Ready!**

---

👉 Do you want me to **continue with Unit V (Web Security & SEO)** in the same format, or **compile Units I–IV into a PDF now** (with diagrams and flowcharts like MVC, React Lifecycle, MongoDB structure)?
