## 📘 **Overview of Software Dependability**

---

### ✅ **Definition**

**Software Dependability** refers to the **trustworthiness** of a software system such that reliance can justifiably be placed on the service it delivers.

> “A dependable system is one that is **available**, **reliable**, **safe**, **secure**, and **maintainable** under expected and unexpected conditions.”

---

### 🧠 **Need for Software Dependability**

* Software is used in **critical domains** like healthcare, aviation, banking, military, etc.
* **Failure of software** can lead to loss of **life, money, or data**.
* Builds **user trust** and ensures **business continuity**.
* Essential in **mission-critical** and **safety-critical systems**.

---

### 🔑 **Attributes of Software Dependability**

| Attribute           | Explanation                                                  |
| ------------------- | ------------------------------------------------------------ |
| **Availability**    | The system is operational and accessible when needed.        |
| **Reliability**     | The system performs correct functions over a period.         |
| **Safety**          | Prevents risk of harm or damage to users or environment.     |
| **Security**        | Protects against unauthorized access, attacks, or data loss. |
| **Maintainability** | Ease of fixing bugs and updating the system.                 |

---

### ⚠️ **Causes of Software Failure**

* Programming errors or bugs
* Hardware failure
* Human error
* Cyber-attacks
* Environmental factors (e.g., power loss)

---

### 🛠️ **Dependability Enhancement Techniques**

1. **Fault Prevention** – Avoid introducing faults during development.
2. **Fault Removal** – Testing, debugging, and verification.
3. **Fault Tolerance** – Continue functioning even if faults occur.
4. **Fault Forecasting** – Predict fault occurrence and impact.

---

### 🏥 **Dependability in Critical Systems**

* **Safety-critical**: Failure may cause injury/death (e.g., pacemaker, aircraft software).
* **Mission-critical**: Must run continuously without disruption (e.g., banking).

---

### 📌 **Summary**

* Software dependability is crucial in modern systems.
* It involves building systems that are **trustworthy, safe, and reliable**.
* Includes techniques for preventing, detecting, and tolerating faults.

---

### ❓ **Likely Exam Question**

**Q: Explain the overview of software dependability. Why is it important in today’s systems?** *(7 marks)*

---

## 📘 **Key Dimensions of Software Dependability**

---

### ✅ 1. **Availability**

* **Definition**: The system is **operational and accessible** when required for use.
* **Focus**: Uptime.
* **Example**: A website should be available 24/7 without downtime.

---

### ✅ 2. **Reliability**

* **Definition**: The system should perform its **functions correctly** over time without failure.
* **Focus**: Continuous correct functioning.
* **Example**: A banking app that performs correct transactions for months.

---

### ✅ 3. **Safety**

* **Definition**: The system should operate without causing **unacceptable harm or risk** to people or the environment.
* **Focus**: Preventing hazardous behavior.
* **Example**: A pacemaker must never malfunction in a way that risks patient life.

---

### ✅ 4. **Security**

* **Definition**: Protection of the system against **unauthorized access, attacks, and data breaches**.
* **Focus**: Confidentiality, Integrity, Availability (CIA).
* **Example**: Secure login system for online banking.

---

### ✅ 5. **Fault**

* **Definition**: A **defect or flaw** in the system (often in code or logic) that may cause incorrect behavior.
* **Example**: A wrong condition in an `if` statement is a fault.

---

### ✅ 6. **Error**

* **Definition**: A **deviation from the expected internal state** due to a fault.
* **Relation**: Fault → causes → Error
* **Example**: Due to the above faulty `if` condition, the system sets a wrong variable value.

---

### ✅ 7. **Failure**

* **Definition**: The system's **observable behavior deviates from the expected result**.
* **Relation**: Error → causes → Failure
* **Example**: The system displays incorrect output or crashes during use.

---

### 🔁 **Relation between Fault, Error, and Failure:**

```
Fault → Error → Failure
(Defect) → (Wrong state) → (Wrong behavior/output)
```

---

### 📝 **Summary Table:**

| Dimension    | Focus Area                  | Key Concern                       |
| ------------ | --------------------------- | --------------------------------- |
| Availability | System is up and usable     | Reduce downtime                   |
| Reliability  | Correct service delivery    | Long-term correctness             |
| Safety       | No harm to users            | Avoid dangerous situations        |
| Security     | Protected system            | Prevent threats and data breaches |
| Fault        | Defect in code              | Cause of error                    |
| Error        | Incorrect internal state    | May lead to failure               |
| Failure      | Incorrect external behavior | System does not work as expected  |

---

### ❓ **Possible Exam Question**

> Explain the key dimensions of software dependability including fault, error, and failure with examples. *(8 marks)*

---

## 🔧 **Fault Tolerance and Recovery Techniques**

---

### ✅ **What is Fault Tolerance?**

* **Fault Tolerance** is the ability of a system to **continue functioning correctly even when faults occur**.
* Goal: Prevent **errors and failures** from affecting system service.

> "A fault-tolerant system anticipates, detects, and handles faults **gracefully** without interrupting the service."

---

### 🔁 **Why is Fault Tolerance Important?**

* Ensures **system availability** even in case of failures.
* Prevents **downtime** in mission-critical and real-time systems.
* Essential in **banking, aviation, healthcare**, etc.

---

## 🛠 **Fault Tolerance Techniques**

### ✅ 1. **Redundancy**

* Using **duplicate components** (hardware/software) to take over in case of failure.

**Types:**

* **Hardware redundancy**: Backup servers, power supplies.
* **Software redundancy**: Multiple code paths or modules performing the same task.

### ✅ 2. **Recovery Blocks**

* Try main block → if it fails, execute **alternative block** (recovery code).
* Includes **acceptance tests** to check result correctness.

### ✅ 3. **N-Version Programming**

* **Multiple teams** develop different versions of the same module independently.
* All versions run in parallel → results are compared → **majority wins**.

### ✅ 4. **Checkpoint and Rollback**

* System state is saved (checkpoint).
* On failure → system rolls back to the **last safe state**.

**Used in**: Databases, distributed systems.

### ✅ 5. **Watchdog Timers**

* Monitors processes and takes action if they **exceed expected time** or crash.
* Example: Restarting a frozen service.

---

## 🔁 **Recovery Techniques**

### ✅ 1. **Forward Recovery**

* Try to bring the system into a **correct state** after a fault.
* Fix the error and continue — without going back.

### ✅ 2. **Backward Recovery (Rollback)**

* Return to a **previous error-free state** using checkpoints.
* Used when forward recovery is not possible or too complex.

### ✅ 3. **Graceful Degradation**

* System continues working with **reduced functionality**.
* Example: Google Search still works in “lite mode” during partial outage.

---

### 📌 **Summary:**

> Fault tolerance ensures **system dependability** by handling faults using redundancy, backup plans, and recovery strategies. It’s a **core concept** in reliable software design.

---

### ❓ **Likely Exam Question:**

**Q: What is fault tolerance? Explain different fault tolerance and recovery techniques with examples.** *(8 marks)*

---


Here are the **most important exam questions** from **Chapter 1: Software Dependability**, selected based on their high probability (7–8 mark range):

---

## 📌 **Important Questions – Software Dependability (Chapter 1)**

### 🔴 **Very Important (Most Likely to Appear)**

1. **Define software dependability. Explain its key attributes with examples.**
   *(Availability, Reliability, Safety, Security, Maintainability)*
   ➤ *(8 marks)*

2. **What is fault tolerance? Explain different fault tolerance and recovery techniques.**
   ➤ *(8 marks)*

3. **Differentiate between fault, error, and failure. Explain their relationship with examples.**
   ➤ *(7 marks)*

---

### 🟡 **Moderately Important**

4. **Why is software dependability important in modern computing?**
   ➤ *(7 marks)*

5. **Explain the causes of software failure and how dependability addresses them.**
   ➤ *(7 marks)*

6. **Discuss the techniques used to achieve software dependability.**
   ➤ *(7 marks)*

---

### 📝 **Pro Tip:**

If you’re short on time, **focus deeply on Q1, Q2, and Q3** — these are **frequent core concepts** in past papers and interviews.

---

### Important Questions – Software Dependability (Chapter 1 Notebooklm)

#### Very Important (Most Likely to Appear)

*   **Define software dependability.** Explain its key attributes with examples (Availability, Reliability, Safety, Security, Maintainability).
*   **What is fault tolerance?** Explain different fault tolerance and recovery techniques with examples.
*   **Differentiate between fault, error, and failure.** Explain their relationship with examples.

#### Moderately Important

*   **Why is software dependability important in modern computing?**
*   **Explain the causes of software failure** and how dependability addresses them.
*   **Discuss the techniques used to achieve software dependability.**

#### Additional Potential Exam Questions

*   **Explain the overview of software dependability.** Why is it important in today’s systems?
*   **Explain the key dimensions of software dependability** including fault, error, and failure with examples.