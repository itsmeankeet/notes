# 🔁 **Managing Changes and Updates in Dependable Systems**

Managing changes in dependable systems is **critical** because even small changes can introduce **new faults, security risks, or reduce reliability**. This process ensures that updates maintain (or enhance) the **system’s dependability**.

---

## ✅ **Why It’s Important**

* Dependable systems are used in **critical areas** (e.g., healthcare, banking, aviation).
* Uncontrolled changes can lead to **system failure, data loss, or security breaches**.

---

## 🔧 **Steps to Manage Changes and Updates**

| Step                             | Description                                                                      |
| -------------------------------- | -------------------------------------------------------------------------------- |
| **1. Change Request Submission** | Formal submission of proposed change by stakeholder, user, or developer.         |
| **2. Impact Analysis**           | Analyze how the change affects existing modules, performance, and dependability. |
| **3. Risk Assessment**           | Identify potential risks like fault introduction, security issues, or downtime.  |
| **4. Planning the Change**       | Define scope, schedule, resources, and rollback strategy.                        |
| **5. Implementation**            | Carefully apply the update or change (code, config, infra).                      |
| **6. Testing and Verification**  | Re-run unit, integration, regression, and acceptance tests.                      |
| **7. Documentation Update**      | Reflect the changes in user guides, logs, architecture, etc.                     |
| **8. Deployment**                | Release the update in **phased**, **tested** environments.                       |
| **9. Monitoring and Feedback**   | Track performance and issues post-update; collect user feedback.                 |

---

## 🧠 **Key Practices for Dependable Change Management**

| Practice                        | Benefit                                             |
| ------------------------------- | --------------------------------------------------- |
| **Version Control**             | Track code changes and maintain rollback capability |
| **Regression Testing**          | Ensure new updates don’t break old features         |
| **Automated CI/CD**             | Reliable and repeatable deployment process          |
| **Rollback Plan**               | Safe recovery in case an update fails               |
| **Access Control & Audit Logs** | Trace who made what change and when                 |

---

## 🔐 **In Safety-Critical Systems (e.g., medical, aviation):**

* Must follow strict **certification and documentation** procedures.
* Changes may need **formal verification** or **regulatory approval**.

---

# 🔗 **Handling Dependencies and Ensuring Consistency**

*(In Dependable Software Systems)*

---

## ✅ **Why It Matters**

In dependable systems, **multiple modules or services depend on each other** (e.g., databases, APIs, libraries).
Unmanaged dependencies can lead to:

* **System failures**
* **Inconsistencies in data/state**
* **Security loopholes**

---

## 🔹 **What Are Dependencies?**

> **Dependencies** are components (libraries, services, modules) that a system **relies on to function correctly**.

### 🧠 Examples:

* External APIs (e.g., payment gateways)
* Third-party libraries (e.g., cryptography modules)
* Internal subsystems (e.g., user auth → profile service)

---

## 🔧 **How to Handle Dependencies Effectively**

| Technique                       | Purpose & Benefit                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------ |
| **Dependency Mapping**          | Create diagrams of component relationships to track what depends on what             |
| **Version Pinning**             | Lock dependency versions to avoid unexpected changes (e.g., via `package-lock.json`) |
| **Automated Dependency Checks** | Use tools (e.g., Dependabot, npm audit) to find outdated or vulnerable packages      |
| **Loose Coupling**              | Design components/modules to be independent and interchangeable                      |
| **Redundancy**                  | Use backups/mirrors for critical dependencies                                        |
| **Dependency Injection**        | Allow flexible assignment of dependencies (e.g., for testing/fault tolerance)        |

---

## 🔁 **Ensuring System Consistency**

> Consistency means that the **system state remains correct and predictable** after updates, failures, or parallel operations.

---

### 🛡️ **Key Strategies to Ensure Consistency**

| Technique                  | Description                                                                        |
| -------------------------- | ---------------------------------------------------------------------------------- |
| **Transaction Management** | Use **ACID transactions** to keep databases consistent                             |
| **State Synchronization**  | Sync all components to a shared source of truth (e.g., database, config server)    |
| **Concurrency Control**    | Use **locking**, **semaphores**, or **version control** to prevent race conditions |
| **Atomic Updates**         | Apply all-or-nothing changes (rollback if one step fails)                          |
| **Monitoring & Alerts**    | Track inconsistencies in real-time (e.g., through logs or metrics)                 |

---

## 🧠 Real-World Example

> In a tour booking system:
> If a user pays for a tour but the booking system crashes before saving the record, the system should **either fully complete the transaction or cancel it entirely** — to prevent inconsistent states like "paid but not booked."

---

# 🔄 **Reliability Maintenance Over Time**

*(How to keep software systems reliable in the long run)*

---

## ✅ **What It Means**

> **Reliability maintenance over time** refers to the **continuous efforts to ensure that a software system remains dependable, fault-free, and performs consistently** as it evolves or faces new environments.

---

## 🔹 **Why It’s Important**

* Software **ages** due to:

  * Environmental changes
  * Evolving user needs
  * Technology shifts
  * Accumulated minor faults

Without ongoing maintenance:

* Failure rate increases 📈
* Downtime becomes frequent 🛑
* Users lose trust 💢

---

## 🔧 **Techniques to Maintain Reliability Over Time**

| Strategy                       | Purpose & Impact                                                         |
| ------------------------------ | ------------------------------------------------------------------------ |
| **Preventive Maintenance**     | Code refactoring, memory leak detection, architecture cleanup            |
| **Corrective Maintenance**     | Fixing reported bugs, crashes, and user-reported issues                  |
| **Rejuvenation Techniques**    | Restarting services or resetting memory to prevent software aging        |
| **Monitoring & Logging**       | Track runtime behavior, exceptions, and failure trends                   |
| **Regression Testing**         | Ensures new updates don’t break previous reliable functions              |
| **Fault Tolerance Mechanisms** | Ensure graceful recovery from unexpected issues (e.g., fallback systems) |
| **Redundancy & Backups**       | Reduce single points of failure (e.g., replica servers)                  |
| **Software Reengineering**     | Upgrading internal structure while keeping external behavior same        |
| **Security Updates**           | Protect system reliability from external threats and exploits            |

---

## 🔁 **Metrics Used**

| Metric                                | Description                             |
| ------------------------------------- | --------------------------------------- |
| **MTTF** (Mean Time to Failure)       | Average operational time before failure |
| **MTBF** (Mean Time Between Failures) | MTTF + repair time                      |
| **Availability**                      | Time the system is up vs. total time    |
| **Failure Rate**                      | Number of failures per unit time        |

---

## 🧠 **Example:**

> In an online banking system, periodic testing, memory leak patching, and load balancing ensure that even with new updates or traffic spikes, the system doesn't crash or delay — maintaining long-term reliability.

---

# 📘 **Important & Repeated Questions – Chapter 9**

| 🔢  | Question                                                                                       | Marks | Importance |
| --- | ---------------------------------------------------------------------------------------------- | ----- | ---------- |
| 1️⃣ | **Define software maintenance. Explain its types with suitable examples.**                     | 5–6   | ⭐⭐⭐        |
| 2️⃣ | **Differentiate between software maintenance and software evolution.**                         | 4–5   | ⭐⭐         |
| 3️⃣ | **What is software reengineering? Explain its need and key activities.**                       | 5–6   | ⭐⭐         |
| 5️⃣ | **Describe the steps in managing changes and updates in dependable systems.**                  | 5–6   | ⭐⭐⭐        |
| 6️⃣ | **What are dependencies in software systems? How can we handle them effectively?**             | 5     | ⭐⭐         |
| 7️⃣ | **How can consistency be ensured while handling software dependencies and updates?**           | 5–6   | ⭐⭐         |
| 8️⃣ | **Explain how software reliability is maintained over time. List key practices used.**         | 5–6   | ⭐⭐⭐        |
| 9️⃣ | **Why is software maintenance important? Discuss its role in long-term system dependability.** | 5     | ⭐⭐         |
| 🔟  | **List and explain any four challenges in maintaining large-scale software systems.**          | 4–5   | ⭐⭐         |

---

### 📝 Bonus Tips:

* Expect short notes on: **Corrective maintenance**, **Perfective maintenance**, **Regression testing**, **Version control**
* Can be asked in MCQs or 2-mark short questions.

---