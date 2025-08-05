## 📘 **Software Fault Tolerance (SFT)**

---

### ✅ **Definition:**

> **Software Fault Tolerance** is the ability of a software system to **continue operating correctly even in the presence of faults or failures**.

It ensures that even if parts of the software misbehave, the **overall system still functions safely and reliably**.

---

### 🧠 **Why It’s Needed:**

* Software **never wears out**, but it can still fail due to:

  * Logic errors
  * Data corruption
  * Unexpected conditions
* Critical systems (e.g., **aircraft control, banking, medical devices**) can't afford to crash
* Fault tolerance ensures **graceful degradation**, not catastrophic failure

---

### 🎯 **Goals of Software Fault Tolerance:**

1. **Detect** faults early
2. **Mask** or handle errors without system crash
3. **Recover** to a safe state
4. **Maintain system service continuity**

---

### ✅ **Main Fault Tolerance Techniques:**

| Technique                    | Purpose                                              |
| ---------------------------- | ---------------------------------------------------- |
| **Redundancy**               | Duplicate components to take over if one fails       |
| **Recovery Blocks**          | Backup code blocks if main one fails                 |
| **N-Version Programming**    | Run different versions of the same logic in parallel |
| **Checkpointing & Rollback** | Save system state to recover from failure            |
| **Exception Handling**       | Catch and recover from unexpected errors             |
| **Watchdog Timers**          | Monitor and reset hung processes                     |

---

### 🧩 **Key Properties of Fault-Tolerant Systems:**

* **Fail-safe**: Defaults to safe condition
* **Fail-operational**: Continues functioning in degraded mode
* **Self-checking**: Can detect internal issues
* **Recovery-capable**: Can roll back or restart

---

### 🔍 **Example:**

In an aircraft autopilot system:

* If the primary flight control module fails, a **backup software module** takes over instantly without affecting the flight.

---

### ❓ **Possible Exam Question:**

> ⭐⭐⭐ **Q: What is software fault tolerance? Why is it important in safety-critical systems? Explain with examples and techniques.** *(7–8 marks)*

---
Excellent! Let's cover **System Survivability** and how it's **measured** — this is often asked as a **standalone question** or as part of fault tolerance discussions.

---

## 📘 **System Survivability**

---

### ✅ **Definition:**

> **System survivability** is the system’s ability to **continue performing essential functions** during and after a **failure, attack, or disruption**.

It is especially important in **critical infrastructures** (e.g., defense, healthcare, banking) where **complete failure is unacceptable**.

---

### 🎯 **Key Goals of Survivability:**

1. **Resistance** – Ability to **avoid or withstand faults/attacks**
2. **Recognition** – Ability to **detect that a failure/attack occurred**
3. **Recovery** – Ability to **restore essential services**
4. **Adaptation** – Modify system behavior to improve future resilience

---

### ✅ **Difference: Reliability vs Survivability**

| Aspect       | Reliability                  | Survivability                          |
| ------------ | ---------------------------- | -------------------------------------- |
| Focus        | Continuous correct operation | Operating even under faults or attacks |
| Failure Mode | System stops or crashes      | System degrades gracefully             |
| Priority     | Avoiding failure             | Recovering from failure                |

---

## 📊 **Measuring System Survivability**

Survivability is measured by how well and how long a system can **sustain its critical services** in the presence of faults or attacks.

---

### 🔍 **Example:**

If an online banking system experiences a cyberattack:

* **Survivability** is high if users can still view balances and transfer money (even if some reports are delayed).
* It's **measured** by uptime of core functions during the event.

---

### ❓ **Possible Exam Question:**

> ⭐⭐⭐ **Q: Define system survivability. How is it different from reliability? Explain how system survivability is measured with an example.** *(7–8 marks)*

---

## 📏 **Measuring System Survivability**

---

### ✅ **Definition Recap:**

> **System Survivability** is the ability of a system to **continue delivering essential services** even when under **faults, failures, or attacks**.

Unlike reliability (which measures *how long before failure*), **survivability measures how well a system sustains operations *during* and *after* failure**.

---

## ✅ **Key Metrics to Measure Survivability:**

---

### 🔹 **1. Service Availability Over Time**

$$
\text{Survivability} = \frac{\text{Time Essential Services Are Available}}{\text{Total Observation Time}}
$$

* This metric checks **how long the system can keep functioning** during disruptions.
* Useful for mission-critical systems like hospital monitors, ATMs, or control rooms.

---

### 🔹 **2. Degradation Level**

> Measures **what portion of the system remains operational** during the fault or failure.

$$
\text{Degradation Level} = \frac{\text{Functional Output During Fault}}{\text{Full Functional Output}}
$$

* Example: If a server handles 1000 users normally but only 600 during an attack → degradation level = 60%

---

### 🔹 **3. Time to Recovery (TTR)**

* Time taken to **restore essential services** after a failure.
* Lower TTR = Higher survivability

---

### 🔹 **4. Survivability Index (SI)**

> A combined metric to evaluate survivability by considering:

* Availability
* Detection Time
* Recovery Time
* Degradation Level

There’s no single fixed formula — it's often customized per system — but conceptually:

$$
\text{SI} = f(\text{Availability}, \text{Service Quality During Fault}, \text{Time to Recovery})
$$

---

### 🔹 **5. Mean Time to Service Restoration (MTSR)**

Like MTTR but focused on **restoring services** (even partial):

$$
\text{MTSR} = \frac{\text{Total Downtime}}{\text{Number of Failures}}
$$

---

## 📊 **Example:**

A hospital system must keep vital stats monitoring online 24/7.

* In 30 days, it had **3 failures**, each lasting 2 hours.
* During each failure, **core monitoring worked at 80%**.

**Metrics:**

* Total downtime = 6 hours
* Total observation time = 720 hours
* Availability = $\frac{714}{720} = 99.17\%$
* Degradation = 80% service during downtime
* TTR = 2 hours

---

### ❓ **Likely Exam Question:**

> ⭐⭐⭐ **Q: How is system survivability measured? Explain various metrics used to evaluate survivability with examples.**

---

## 📘 **Design Patterns for Fault Tolerance**

---

### ✅ **Definition:**

> **Fault-tolerant design patterns** are **reusable solutions** to common problems in building software systems that need to **handle faults, recover from errors, and ensure continuity**.

They help software developers **systematically introduce fault tolerance** into the system architecture or code.

---

## 🧩 **Common Fault Tolerance Design Patterns**

---

### 🔹 1. **Recovery Block Pattern**

> Executes a **primary block**, and if it fails a test, switches to **alternate blocks**.

**Structure:**

```
Ensure (Acceptance Test)
  Attempt Primary Block
  If fail → Try Secondary Block
  If fail → Try Tertiary Block ...
```

* Used when there are multiple ways to implement a function
* Suitable for real-time or mission-critical systems

---

### 🔹 2. **N-Version Programming Pattern (NVP)**

> Run **N independently developed versions** of a component in **parallel**, and use **majority voting** to decide the output.

* Reduces the risk of common mode failure
* Costly, but reliable
* Example: Used in spacecraft and flight control systems

---

### 🔹 3. **Retry Pattern (Exception Handling)**

> Upon failure, **retry an operation** a fixed number of times before failing completely.

* Often used in **network operations**, **API calls**, **database writes**
* Can use **exponential backoff** to avoid flooding

---

### 🔹 4. **Checkpoint and Rollback Pattern**

> Save the system state at **checkpoints**. On failure, **rollback** to the last good state.

* Useful in **transaction processing**, **databases**, **long-running computations**

---

### 🔹 5. **Circuit Breaker Pattern**

> Prevents a system from repeatedly trying to perform an operation likely to fail.

* **Open**: Stop requests temporarily
* **Half-Open**: Test if service has recovered
* **Closed**: Allow requests if healthy

✅ Common in **distributed systems**, **microservices**, **cloud applications**

---

### 🔹 6. **Watchdog Timer Pattern**

> A **timer monitors a process**, and if it doesn't respond in time, the watchdog **resets or restarts** it.

* Found in **embedded systems**, **OS kernels**, **robotics**

---

### 🔹 7. **Voting Pattern (Consensus)**

> Run multiple **redundant components**, compare results, and **choose the majority**.

* Used in **avionics**, **nuclear control**, and **blockchain systems**

---

## 🧠 **Summary Table**

| Pattern               | Purpose                             | Use Case                        |
| --------------------- | ----------------------------------- | ------------------------------- |
| Recovery Block        | Alternate backup logic on failure   | Safety-critical systems         |
| N-Version Programming | Multiple versions for redundancy    | Spacecraft, aviation            |
| Retry / Exception     | Re-attempt failed operations        | APIs, cloud services            |
| Checkpoint & Rollback | Revert to known-good state          | Databases, OS, computation      |
| Circuit Breaker       | Prevent overload on failing service | Microservices, cloud apps       |
| Watchdog Timer        | Detect hangs and restart            | Embedded systems, real-time OS  |
| Voting / Consensus    | Compare and select correct result   | Flight control, distributed DBs |

---

### ❓ **Likely Exam Question:**

> ⭐⭐⭐ **Q: Explain any four design patterns used for implementing fault tolerance in software systems. Illustrate with examples.** *(7–8 marks)*

---

## 📘 **Fault Minimization and Tolerance Techniques**

---

### ✅ **1. Fault Minimization**

> Fault minimization involves **reducing the introduction of faults** into the software **during development** through prevention and quality assurance.

---

### 🔹 **Techniques for Fault Minimization:**

| Technique                      | Description                                                         |
| ------------------------------ | ------------------------------------------------------------------- |
| **Formal Methods**             | Use of mathematical proofs to specify and verify correctness        |
| **Code Reviews & Inspections** | Manual peer review to catch design and logic flaws early            |
| **Static Code Analysis**       | Automated tools to catch syntax and logic errors                    |
| **Design Patterns**            | Reusable solutions to avoid common faults                           |
| **Following Standards**        | Using reliable coding standards (e.g., MISRA C, ISO 26262, DO-178C) |
| **Unit & Integration Testing** | Systematic testing of components to find and eliminate faults early |

✅ **Goal:** Prevent faults from entering the software in the first place.

---

### ✅ **2. Fault Tolerance**

> Fault tolerance ensures that **even if faults occur**, the system **continues to function correctly or safely**.

---

### 🔹 **Techniques for Fault Tolerance:**

| Technique                    | Description                                                           |
| ---------------------------- | --------------------------------------------------------------------- |
| **Redundancy**               | Use of backup hardware, software, or data to take over during failure |
| **Recovery Blocks**          | Alternate blocks of code executed if the primary block fails a test   |
| **N-Version Programming**    | Run multiple independently developed versions in parallel and vote    |
| **Exception Handling**       | Code that catches and handles runtime errors gracefully               |
| **Watchdog Timers**          | Reset or recover the system if it hangs or behaves incorrectly        |
| **Checkpointing & Rollback** | Save system state and roll back after a failure                       |

✅ **Goal:** Let the system **detect**, **contain**, and **recover** from faults.

---

### 🔁 **How They Work Together:**

| Phase            | Focus            | Example                        |
| ---------------- | ---------------- | ------------------------------ |
| **Minimization** | *Prevent faults* | Formal methods, testing        |
| **Tolerance**    | *Survive faults* | Redundancy, rollback, recovery |

---

### 🔍 **Real-World Example:**

In a **spacecraft control system**:

* **Fault minimization**: Code is formally verified and peer-reviewed
* **Fault tolerance**: Triple-redundant hardware modules with voting logic

---

### ❓ **Likely Exam Question:**

> ⭐⭐⭐ **Q: Explain fault minimization and fault tolerance techniques in software systems. Give suitable examples.** *(7–8 marks)*

---

Great! Since **Chapter 6 covers 6 hours out of 45**, it holds significant weight — you can expect **at least one question**, possibly a **7–8 mark question**, from this section.

---

## 📘 **Chapter 6 – Most Important & Repetitive Questions**

🕒 **Time Coverage: 6 hours out of 45**

---

### 🔴 **⭐⭐⭐ Very Important (7–8 Marks)**

1. **What is software fault tolerance? Explain the need and key techniques used to achieve fault-tolerant systems.**

2. **Differentiate between fault minimization and fault tolerance. Explain any two techniques for each with examples.**

3. **Explain the Recovery Block and N-Version Programming techniques. Compare their working and applications.**

4. **What is system survivability? How is it measured? Explain with suitable metrics and examples.**

5. **Describe design patterns for software fault tolerance. Explain at least four patterns with examples.**

---

### 🟡 **⭐⭐ Medium Importance (5 Marks)**

6. **What is checkpointing and rollback? How does it help in building fault-tolerant systems?**

7. **Explain the role of redundancy in software fault tolerance. List types of redundancy used in software systems.**

8. **What is a watchdog timer? How does it contribute to system reliability and fault detection?**

---

### 🔢 **Likely Numerical or Diagram-Based (If Applicable)**

9. **Draw and explain the structure of a Recovery Block architecture.**
10. **Draw a comparison chart between Recovery Blocks and N-Version Programming.**

---

## 🧠 **Tip for Exams:**

You’re likely to get a **design-based question** asking you to **recommend or explain fault-tolerant techniques** for a given
