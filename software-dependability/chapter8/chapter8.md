# 📘 **Chapter 8: Software Security**

⏱️ **(Approx. 6 hours out of 45 total hours)**
This chapter focuses on how to **protect software systems from threats** and **ensure integrity, confidentiality, and availability**.

---

## ✅ **Key Topics Covered in Software Security**

---

### 🔹 **1. Introduction to Software Security**

> **Software Security** refers to the **protection of software systems from malicious attacks, misuse, and failures** due to security vulnerabilities.

* Focuses on **preventing unauthorized access, data breaches, system compromise**
* A subset of **overall software dependability**

---

### 🔹 **2. Key Security Objectives (CIA Triad)**

| Objective           | Description                                 |
| ------------------- | ------------------------------------------- |
| **Confidentiality** | Preventing unauthorized access to data      |
| **Integrity**       | Ensuring data is not tampered with          |
| **Availability**    | Ensuring systems are accessible when needed |

---

### 🔹 **3. Common Threats to Software Systems**

* **Malware (Viruses, Worms, Trojans)**
* **Phishing and Social Engineering**
* **SQL Injection and XSS Attacks**
* **Denial of Service (DoS / DDoS)**
* **Insider Threats**
* **Man-in-the-Middle Attacks (MITM)**

---

### 🔹 **4. Secure Software Development Lifecycle (SSDLC)**

> Integrating security practices into **every phase** of software development.

#### 🔐 Key Phases:

1. **Requirement Analysis** – define security requirements
2. **Design** – threat modeling, secure architecture
3. **Implementation** – secure coding practices
4. **Testing** – static/dynamic analysis, penetration testing
5. **Deployment** – secure configuration and patching
6. **Maintenance** – continuous monitoring and updates

--- 

## 📝 **Most Expected Exam Questions**

### 🔴 ⭐⭐⭐ (7–8 marks)

1. What is software security? Discuss major threats and techniques to mitigate them.
2. Explain the role of SSDLC in ensuring software security.
3. Describe the CIA triad with suitable examples in software systems.

### 🟡 ⭐⭐ (5 marks)

4. Compare authentication and authorization with examples.
5. What is input validation? Why is it important in security?
6. Explain the role of encryption in securing software applications.

---

# 🔐 **Relationship Between Software Security and Dependability**

---

## ✅ **Definition Recap**

| Term              | Meaning                                                                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Security**      | Protects software from unauthorized access, misuse, and malicious attacks.                                                                                   |
| **Dependability** | The ability of software to **deliver service that can justifiably be trusted** — includes reliability, availability, safety, integrity, and maintainability. |

---

## 🔗 **How Security and Dependability Are Related**

1. **Security is a core component of dependability**

   * A system **cannot be dependable if it is not secure**.
   * Breaches compromise **confidentiality**, **integrity**, and **availability**.

2. **Security affects all dependability attributes:**

   | Dependability Attribute | Impact of Poor Security                                                        |
   | ----------------------- | ------------------------------------------------------------------------------ |
   | **Availability**        | Denial-of-service attacks can make systems unavailable                         |
   | **Reliability**         | Malicious input can cause crashes or failures                                  |
   | **Integrity**           | Hackers can modify or corrupt data                                             |
   | **Safety**              | Security flaws in critical systems (e.g. medical, aviation) can endanger lives |
   | **Maintainability**     | Securing a system increases complexity of maintenance                          |

3. **Mutual Reinforcement:**

   * A **dependable system** must be **secure**, and
   * A **secure system** contributes to overall **dependability**.

---

## 🧠 **Real-World Example**

> A **banking app** that crashes frequently or is vulnerable to attacks **cannot be trusted**.
> Ensuring **secure login, encrypted data, and reliable access** makes it **dependable**.

---

# 📘 **Software Requirements for Dependable Systems**

---

## ✅ **What It Means**

> These are the **specific requirements and constraints** that must be defined **early in the development process** to ensure the system is **reliable, safe, secure, and available**.

Dependable systems are often used in **critical domains** like healthcare, banking, aerospace, and defense — where failure is **not acceptable**.

---

## 🔹 **Types of Software Requirements for Dependability**

| Type                                      | Description                                      | Example                                                   |
| ----------------------------------------- | ------------------------------------------------ | --------------------------------------------------------- |
| **1. Functional Requirements**            | Define what the system must do                   | “System shall authenticate users before granting access.” |
| **2. Non-Functional Requirements (NFRs)** | Define how the system behaves                    | Performance, availability, usability, etc.                |
| **3. Reliability Requirements**           | Define expected reliability and failure behavior | “System must operate for 99.99% of time.”                 |
| **4. Availability Requirements**          | Ensure system remains operational                | “Maximum downtime should not exceed 5 minutes/month.”     |
| **5. Security Requirements**              | Prevent unauthorized access and attacks          | Encryption, secure login, audit trails                    |
| **6. Safety Requirements**                | Prevent harm to people or environment            | “System must shut down if temperature exceeds 100°C.”     |
| **7. Maintainability Requirements**       | Ease of fixing bugs and updating system          | “Code should be modular and well documented.”             |
| **8. Fault-Tolerance Requirements**       | Ensure system can recover from faults            | “If a node fails, reroute requests to backup node.”       |

---

# 🔐 **Secure System Design Principles**

These principles help developers **design software systems that are resistant to security threats**, including unauthorized access, data breaches, and attacks.

---

## ✅ **Key Principles of Secure System Design**

---

### 🔸 1. **Least Privilege**

> Every user or process should have the **minimum level of access** required to perform its task.

* Reduces the damage from accidents or attacks.
* 📝 *Example:* A guest user can view data but not edit it.

---

### 🔸 2. **Defense in Depth**

> Use **multiple layers of security controls** so if one fails, others still protect the system.

* Includes firewalls, authentication, encryption, and intrusion detection.
* 📝 *Example:* Even if a hacker bypasses a password, they face a 2FA barrier.

---

### 🔸 3. **Fail-Safe Defaults**

> Default configuration should **deny access** unless it is explicitly granted.

* Prevents unintended access from misconfigurations.
* 📝 *Example:* File permissions set to "no access" unless user is verified.

---

### 🔸 4. **Economy of Mechanism**

> Design should be **simple and small**—simpler systems are easier to secure and audit.

* Reduces bugs and hidden vulnerabilities.
* 📝 *Example:* Minimalist code for login functionality.

---

### 🔸 5. **Complete Mediation**

> **Every access** to a resource must be checked for permissions — not just the first time.

* Prevents security bypass via cached permissions.
* 📝 *Example:* Always validate session tokens on every API call.

---

### 🔸 6. **Open Design**

> The **security should not depend on secrecy of design**, but rather on well-tested algorithms and controls.

* Promotes peer review and robustness.
* 📝 *Example:* Using open-source encryption algorithms (like AES) rather than custom cryptography.

---

### 🔸 7. **Separation of Duties**

> Divide responsibilities among multiple users/processes to **prevent misuse**.

* 📝 *Example:* One person enters payroll data, another approves it.

---

### 🔸 8. **Least Common Mechanism**

> Shared resources (like logs or memory) should be minimized to **avoid information leakage** between users.

---

### 🔸 9. **Psychological Acceptability**

> Security measures should be **easy to use** so users don’t avoid or bypass them.

* 📝 *Example:* Password requirements that are strong but not overly complex.

---

### 🔸 10. **Auditability**

> The system should support **logging and monitoring** of activities for detecting and investigating attacks.

---

## 📌 Bonus Principle (Modern Relevance)

### 🔸 11. **Zero Trust Architecture**

> Never trust, always verify — all users and devices must be authenticated and authorized continuously.

---

# 🛡️ **Security Testing vs. Assurance Testing**
## ✅ **1. Security Testing**

> **Security Testing** is the process of identifying **vulnerabilities, threats, and risks** in a software system to prevent **unauthorized access** or **data breaches**.

### 🔍 **Objectives:**

* Verify **confidentiality**, **integrity**, and **authentication**
* Identify common **security flaws** (e.g., SQL injection, XSS, buffer overflow)
* Test system response to **attacks and misuse**

### 🔧 **Common Techniques:**

* **Penetration Testing**
* **Vulnerability Scanning**
* **Fuzz Testing**
* **Ethical Hacking**
* **Static & Dynamic Code Analysis**

### 🧠 **Example:**

A penetration tester simulates a cyberattack to check whether login authentication can be bypassed.

---

## ✅ **2. Assurance Testing**

> **Assurance Testing** ensures that the software **meets its dependability and trustworthiness goals**, especially under **unexpected or faulty conditions**.

### 🎯 **Objectives:**

* Validate **reliability**, **availability**, **fault tolerance**, and **maintainability**
* Prove that system will behave **safely and correctly**, even during faults
* Confirm that security, safety, and performance requirements are met

### 🧪 **Common Techniques:**

* **Fault Injection Testing**
* **Formal Verification**
* **Stress Testing**
* **Recovery Testing**
* **Reliability Growth Models**

### 🧠 **Example:**

Injecting a simulated hardware fault and testing whether the system recovers gracefully without data loss.

---

## 🆚 **Security Testing vs. Assurance Testing – Comparison Table**

| Feature             | Security Testing                               | Assurance Testing                           |
| ------------------- | ---------------------------------------------- | ------------------------------------------- |
| **Focus**           | Identifying security vulnerabilities           | Validating dependability attributes         |
| **Goal**            | Prevent breaches, attacks, unauthorized access | Ensure system behaves reliably under stress |
| **Techniques Used** | Pen-testing, scanning, fuzzing                 | Fault injection, recovery, stress testing   |
| **When Used**       | Post-implementation & regularly                | During testing and verification stages      |
| **Type**            | Usually dynamic                                | Can be static, dynamic, or formal           |
| **Example**         | Testing for SQL injection                      | Checking system restart after crash         |

---

# 🛡️ **Common Vulnerabilities and Attack Vectors**

> These are the **weaknesses (vulnerabilities)** in a software system and the **paths (attack vectors)** that attackers exploit to gain unauthorized access, steal data, or harm the system.

---

## ✅ **1. Common Vulnerabilities**

| Vulnerability                         | Description                                                       | Example                        |
| ------------------------------------- | ----------------------------------------------------------------- | ------------------------------ |
| **SQL Injection**                     | Injecting malicious SQL code via input fields                     | `OR '1'='1'` bypasses login    |
| **Cross-Site Scripting (XSS)**        | Inserting scripts into web pages to run in a user's browser       | Stealing cookies via scripts   |
| **Buffer Overflow**                   | Writing data beyond buffer limits, corrupting memory              | Crashing program or code exec  |
| **Broken Authentication**             | Poor session/token handling allows attackers to impersonate users | Reusing stolen session cookies |
| **Sensitive Data Exposure**           | Unencrypted or poorly protected confidential data                 | Passwords in plain text        |
| **Security Misconfiguration**         | Default passwords, open ports, verbose error messages             | Admin\:admin credentials       |
| **Insecure Deserialization**          | Executing malicious code during deserialization                   | Remote Code Execution (RCE)    |
| **Cross-Site Request Forgery (CSRF)** | Tricks user into making unwanted actions via their session        | Auto money transfer click      |
| **Insufficient Logging & Monitoring** | Failure to track or detect suspicious activity                    | No alerts during brute-force   |

---

## 🔓 **2. Common Attack Vectors**

| Attack Vector               | How It Works                                                          |
| --------------------------- | --------------------------------------------------------------------- |
| **Phishing Emails**         | Tricking users into clicking malicious links or providing credentials |
| **Malicious Downloads**     | Installing malware via fake or tampered downloads                     |
| **Public Wi-Fi Attacks**    | Intercepting data (MITM) in insecure networks                         |
| **Compromised Websites**    | Injected malware or redirect to phishing sites                        |
| **USB Devices**             | Using infected physical drives to spread malware                      |
| **Remote Desktop Exploits** | Exploiting RDP or VNC misconfigurations for remote access             |
| **Social Engineering**      | Manipulating humans to reveal secrets or perform unsafe actions       |

---

## 🎯 **Real-World Example**

> **Equifax Data Breach (2017)** — Attackers exploited an **unpatched Apache Struts vulnerability** to access sensitive data of **147 million users**.

---

## 🛡️ **Prevention Measures**

| Category           | Controls                                                           |
| ------------------ | ------------------------------------------------------------------ |
| **Code**           | Input validation, escaping output, secure coding standards         |
| **Configuration**  | Disable default accounts, update software, strong firewalls        |
| **Authentication** | MFA (Multi-Factor Auth), session timeout, strong password policies |
| **Monitoring**     | Logging, anomaly detection, SIEM tools                             |

---

Absolutely! Here's a curated list of the **most important and repeated exam questions** from **Chapter 8: Software Security** — covering your 5-hour allocation. These are chosen based on frequency, relevance, and marks weight (from past paper patterns):

---

# ✅ **Most Repeated Questions – Chapter 8: Software Security**

| 🔢  | Question                                                                             | Marks | Importance |
| --- | ------------------------------------------------------------------------------------ | ----- | ---------- |
| 1️⃣ | Explain the **CIA Triad** in software security with suitable examples.               | 5–7   | ⭐⭐⭐        |
| 2️⃣ | Discuss the **relationship between software dependability and security**.            | 5–6   | ⭐⭐⭐        |
| 3️⃣ | What are the **common vulnerabilities and attack vectors** in software systems?      | 6–8   | ⭐⭐⭐        |
| 4️⃣ | Define **software security**. What are the **key requirements** for a secure system? | 5     | ⭐⭐         |
| 5️⃣ | Explain the **secure system design principles**. Describe any 4 with examples.       | 5–6   | ⭐⭐⭐        |
| 6️⃣ | Differentiate between **security testing** and **assurance testing** with examples.  | 5–6   | ⭐⭐⭐        |
| 7️⃣ | What are the **software requirements for a dependable and secure system**?           | 5–6   | ⭐⭐         |
| 8️⃣ | Discuss **SSDLC (Secure Software Development Life Cycle)** and its phases.           | 7–8   | ⭐⭐         |
| 9️⃣ | Explain the need for **authentication and authorization** in software security.      | 5     | ⭐⭐         |
| 🔟  | How do **encryption and hashing** techniques contribute to security?                 | 4–5   | ⭐          |

---

### 🧠 Bonus Tip:

Expect **short notes or MCQs** from:

* Input validation
* Open design principle
* Auditability & logging
* Static vs dynamic analysis tools

---