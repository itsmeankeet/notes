# 🔄 **Software Availability**

---

## ✅ **Definition**

> **Software Availability** is the **probability that a system is operational and accessible when required** for use.

It’s a **key dependability attribute** — especially important in real-time, critical systems (e.g., healthcare, banking, telecom).

---

## 🔹 **Formula for Availability**

$$
\text{Availability (A)} = \frac{\text{MTTF}}{\text{MTTF} + \text{MTTR}}
$$

* **MTTF** = Mean Time To Failure
* **MTTR** = Mean Time To Repair

---

## ✅ **Key Concepts**

| Term                  | Meaning                                                       |
| --------------------- | ------------------------------------------------------------- |
| **High Availability** | System is up and running with minimal downtime (e.g., 99.99%) |
| **Downtime**          | Period when the system is not operational                     |
| **Uptime**            | Time during which system functions correctly                  |
| **Redundancy**        | Use of backup components to increase availability             |

---

## 🔧 **Techniques to Improve Availability**

| Technique             | Description                                    |
| --------------------- | ---------------------------------------------- |
| **Load Balancing**    | Distributes load across multiple systems       |
| **Failover Systems**  | Automatically switch to a backup on failure    |
| **Health Monitoring** | Tracks system status to detect early faults    |
| **Auto-Recovery**     | Systems recover on their own after failure     |
| **Hot Swapping**      | Replace components without stopping the system |

---

## 🧠 Real-World Example

> An **ATM system** must maintain high availability — if one server fails, another should take over instantly without affecting the user experience.

---

## 📝 Sample Answer for Exams (5 Marks)

> Software availability refers to the likelihood that a system is operational at a given time. It is calculated using the ratio of MTTF to the sum of MTTF and MTTR. Techniques to improve availability include redundancy, failover mechanisms, and continuous monitoring. High availability is critical in systems where downtime impacts safety or revenue.

---

# 🌐 **Importance of Availability in Software Dependability**

---

## ✅ **What Is Availability Again?**

> **Availability** is the **readiness of the system to deliver correct service** when requested.

It ensures that the **system is functioning and accessible** during required operating times.

---

## 🔹 **Why Availability Matters in Dependability**

| Reason                                    | Explanation                                                                               |
| ----------------------------------------- | ----------------------------------------------------------------------------------------- |
| **1. User Trust**                         | A highly available system builds user confidence and satisfaction.                        |
| **2. Business Continuity**                | For e-commerce, banking, healthcare — downtime can lead to revenue loss and legal issues. |
| **3. Critical Operations**                | Systems like air traffic control or emergency services must be available 24/7.            |
| **4. Safety & Security**                  | In safety-critical systems, unavailability can risk lives (e.g., hospital software).      |
| **5. Compliance**                         | Regulatory standards (e.g., SLA in cloud services) often mandate minimum availability.    |
| **6. Resilience Indicator**               | Availability reflects the system’s ability to withstand and recover from faults quickly.  |
| **7. Supports Other Dependability Goals** | Without availability, reliability, security, or maintainability lose value.               |

---

## 🧠 Example Scenario

> If a **medical diagnosis software** is unavailable during a critical operation, it directly affects **patient safety** and system reliability — making availability **non-negotiable**.

---

# 📊 **Availability Metrics**

These metrics help **quantify** how dependable and available a software system is over time.

---

## ✅ 1. **Uptime**

> The total time the system is **functioning correctly** and is accessible to users.

$$
\text{Uptime} = \text{Total Time} - \text{Downtime}
$$

* It is often measured in **hours per year, per month, or per week**.
* Uptime is usually expressed as a **percentage** (e.g., 99.9%).

---

## ✅ 2. **Downtime**

> The total time the system is **not operational** or **experiencing a failure**.

Types:

* **Planned Downtime**: Maintenance, updates.
* **Unplanned Downtime**: System crashes, power failures, hardware faults.

---

## ✅ 3. **Availability Ratio**

> Measures the **proportion of time the system is available**.

$$
\text{Availability} = \frac{\text{Uptime}}{\text{Uptime} + \text{Downtime}} = \frac{\text{MTTF}}{\text{MTTF} + \text{MTTR}}
$$

* **MTTF (Mean Time To Failure)**: Avg. time the system runs before failing.
* **MTTR (Mean Time To Repair)**: Avg. time to recover after failure.

---

### 📌 Example:

If a system runs for **1000 hours** and experiences **5 hours** of downtime:

$$
\text{Availability} = \frac{995}{995 + 5} = \frac{995}{1000} = 0.995 = 99.5\%
$$

---

## ✅ **Uptime % Reference Table**

| Uptime % | Approx Downtime/Year |
| -------- | -------------------- |
| 99%      | 3.65 days            |
| 99.9%    | 8.76 hours           |
| 99.99%   | 52.6 minutes         |
| 99.999%  | 5.26 minutes         |

---

## 📝 Sample Answer (5 Marks)

> Availability metrics such as uptime, downtime, and availability ratio are used to assess system dependability. Uptime refers to the operational time of a system, while downtime is the period it's unavailable. The availability ratio is the percentage of total time the system is available, calculated using MTTF and MTTR. These metrics help evaluate system reliability and service continuity.

---

# 📐 **Mathematical Models of Availability**

Mathematical models help **quantify and analyze system availability** using well-defined formulas based on system behavior.

---

## ✅ **1. Instantaneous Availability (A(t))**

> Availability of the system **at a specific time `t`** after startup.

$$
A(t) = \frac{\text{Expected Uptime at time } t}{t}
$$

* Useful for analyzing **short-term** behavior of newly deployed systems.
* Typically used in **transient analysis**.

---

## ✅ **2. Steady-State Availability (A∞)**

> Availability as **time approaches infinity** — i.e., long-term average availability.

$$
A = \frac{\text{MTTF}}{\text{MTTF} + \text{MTTR}}
$$

* Most commonly used metric for **real-world systems**.
* Also called **average availability**.

---

## ✅ **3. Operational Availability (Ao)**

> Takes into account **all sources of downtime**, including administrative and logistic delays.

$$
A_o = \frac{\text{Total Uptime}}{\text{Total Uptime} + \text{Total Downtime}}
$$

Where:

* **Downtime = Maintenance time + Delay time + Logistic support time**

> Used in **military and industrial systems** where support delay impacts performance.

---

## ✅ **4. Two-State Markov Model of Availability**

This is a **stochastic model** where a system can be in:

* **Up State (Operational)**
* **Down State (Failed)**

If:

* Failure rate = **λ (lambda)**
* Repair rate = **μ (mu)**

Then:

$$
A = \frac{\mu}{\lambda + \mu}
$$

### 🧠 Example:

If a system fails once every 100 hours (λ = 1/100 = 0.01), and takes 5 hours to repair (μ = 1/5 = 0.2):

$$
A = \frac{0.2}{0.01 + 0.2} = \frac{0.2}{0.21} ≈ 0.952 = 95.2\%
$$

---

## ✅ **5. Availability in Redundant Systems**

If systems are in **parallel** configuration (backup available), availability increases.

$$
A_{\text{parallel}} = 1 - \prod_{i=1}^{n} (1 - A_i)
$$

* Useful in modeling **fault-tolerant architectures**.

---

## 📝 Sample Answer (6–7 Marks)

> Mathematical models of availability include instantaneous, steady-state, and operational availability. The most common model is steady-state, expressed as A = MTTF / (MTTF + MTTR). In Markov models, availability is calculated using failure and repair rates. These models help evaluate system performance and guide the design of fault-tolerant architectures.

---

# 📘 **Important & Repeated Questions – Chapter 4: Software Availability**

| 🔢  | Question                                                                                                      | Marks | Importance |
| --- | ------------------------------------------------------------------------------------------------------------- | ----- | ---------- |
| 1️⃣ | **Define software availability. Why is it important in dependable systems?**                                  | 4–5   | ⭐⭐⭐        |
| 2️⃣ | **Explain the terms MTTF, MTTR, and MTBF with examples.**                                                     | 4–6   | ⭐⭐⭐        |
| 3️⃣ | **Derive the formula for availability using MTTF and MTTR.**                                                  | 5     | ⭐⭐         |
| 4️⃣ | **What are availability metrics? Explain uptime, downtime, and availability ratio.**                          | 5     | ⭐⭐⭐        |
| 5️⃣ | **Differentiate between instantaneous and steady-state availability.**                                        | 4–5   | ⭐⭐         |
| 6️⃣ | **Explain the two-state Markov model for availability with an example.**                                      | 6–7   | ⭐⭐⭐        |
| 7️⃣ | **Describe operational availability. How is it different from basic availability?**                           | 5     | ⭐⭐         |
| 8️⃣ | **What are some techniques to improve software availability?**                                                | 5     | ⭐⭐         |
| 9️⃣ | **Numerical:** A system runs for 1000 hours, fails 5 times with 1 hour downtime each. Calculate availability. | 4     | ⭐⭐⭐        |
| 🔟  | **Numerical:** Given λ = 0.01/hr, μ = 0.2/hr, compute availability using Markov model.                        | 4–6   | ⭐⭐⭐        |

---

### ✨ Tips:

* **Numericals** are usually based on:

  * `A = MTTF / (MTTF + MTTR)`
  * Markov: `A = μ / (λ + μ)`
* **Theory** is often asked as: definitions, formulas, and short notes.

---