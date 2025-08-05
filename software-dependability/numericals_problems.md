## 📘 **Exam-Important Numerical Questions on Markov Chains**

---

### 🔢 **Q1. Availability from CTMC**

A system has a **failure rate** $\lambda = 0.002$ failures/hour and a **repair rate** $\mu = 0.05$ repairs/hour.

**Tasks**:
a) Calculate the **steady-state availability** of the system.
b) Calculate the **unavailability**.
c) Calculate the **MTTF** and **MTTR**.

✅ *Hint:*

$$
\text{Availability} = \frac{\mu}{\lambda + \mu}
\quad
\text{MTTF} = \frac{1}{\lambda},\quad \text{MTTR} = \frac{1}{\mu}
$$

---

### 🔢 **Q2. MTTF and System Failure Rate**

A **non-repairable system** has 3 components in series:

* A: failure rate $\lambda_A = 0.002$
* B: failure rate $\lambda_B = 0.001$
* C: failure rate $\lambda_C = 0.003$

**Tasks**:
a) Compute **MTTF** of each component.
b) Compute **system MTTF** assuming series configuration.
c) Compute **system failure rate**.

✅ *Hint:*
For series system:

$$
\lambda_{\text{system}} = \lambda_A + \lambda_B + \lambda_C
\quad
\text{MTTF}_{\text{system}} = \frac{1}{\lambda_{\text{system}}}
$$

---

### 🔢 **Q3. Solve a 3-State Transition Matrix (DTMC)**

Given this transition matrix:

| From / To | S1  | S2  | S3  |
| --------- | --- | --- | --- |
| S1        | 0.8 | 0.1 | 0.1 |
| S2        | 0.2 | 0.6 | 0.2 |
| S3        | 0.0 | 0.0 | 1.0 |

**Tasks**:
a) Find **steady-state probabilities** $\pi_1, \pi_2, \pi_3$
b) Interpret the result — what kind of system is this?

✅ *Hint:*
Use balance equations:

$$
\pi = \pi P,\quad \sum \pi_i = 1
$$

---

### 🔢 **Q4. Rate Matrix Construction**

A system has 3 states:

* Operational → Degraded (rate = 0.01)
* Degraded → Failed (rate = 0.02)
* Failed → Operational (rate = 0.05)
* Degraded → Operational (rate = 0.04)

**Tasks**:
a) Construct the **rate matrix (Q matrix)**
b) Write the **balance equations**
c) Solve for **steady-state probabilities**

✅ *Hint:*
Rate matrix rows must sum to **0**
e.g., for state 1: $Q_{11} = -(\text{sum of other transitions})$

---

### 🔢 **Q5. CTMC with Rejuvenation (3 States)**

A server system undergoes rejuvenation. The states are:

* Operational (O), Failed (F), Rejuvenation (R)
* λ (O → F) = 0.005/hr
* μ (F → R) = 0.01/hr
* γ (R → O) = 0.015/hr

**Tasks**:
a) Construct the rate matrix
b) Write the steady-state equations
c) Find the probability that the system is **operational**

---

### 🔢 **Q6. MTBF from Observed Data**

A system was **observed for 2000 hours** and failed **5 times**. The total downtime recorded is **15 hours**.

**Tasks**:
a) Calculate **MTBF**
b) Calculate **MTTF** and **MTTR**
c) Calculate **availability**

✅ *Hint:*

$$
\text{MTBF} = \frac{\text{Total time}}{\text{No. of failures}} = \text{MTTF} + \text{MTTR}
\quad
A = \frac{\text{MTTF}}{\text{MTTF} + \text{MTTR}}
$$

---