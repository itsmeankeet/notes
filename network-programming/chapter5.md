## 🔹 What is Overlapped I/O in Winsock?

**Overlapped I/O** is a method in Windows that allows I/O operations (like `send` or `recv`) to run **asynchronously** — meaning the function returns immediately, and the actual I/O happens in the background. You can continue other tasks while the operation completes.

In Winsock, **Overlapped I/O is used with the functions**:

* `WSASend()`
* `WSARecv()`
* `WSASendTo()`
* `WSARecvFrom()`

---

## 🔸 How It Works

1. You create a socket with **`WSASocket()`** and the flag **`WSA_FLAG_OVERLAPPED`**.
2. You pass an `OVERLAPPED` structure to the I/O function.
3. The function starts the I/O and **returns immediately**.
4. You wait for completion using:

   * `GetOverlappedResult()`
   * An event handle in the `OVERLAPPED` structure
   * I/O Completion Ports (IOCP)
   * A completion routine (callback)

---

## 🧱 Structure Used

### ✅ `OVERLAPPED` Structure:

```cpp
typedef struct _OVERLAPPED {
    ULONG_PTR Internal;
    ULONG_PTR InternalHigh;
    union {
        struct {
            DWORD Offset;
            DWORD OffsetHigh;
        };
        PVOID Pointer;
    };
    HANDLE hEvent;
} OVERLAPPED, *LPOVERLAPPED;
```

---

## 🔧 Typical Overlapped I/O Flow

1. **Create socket**:

```cpp
SOCKET sock = WSASocket(AF_INET, SOCK_STREAM, IPPROTO_TCP, NULL, 0, WSA_FLAG_OVERLAPPED);
```

2. **Prepare buffer and OVERLAPPED**:

```cpp
WSABUF buf;
char data[1024];
buf.buf = data;
buf.len = sizeof(data);

OVERLAPPED ov = {0};
```

3. **Start I/O operation**:

```cpp
DWORD flags = 0, bytesReceived = 0;
int result = WSARecv(sock, &buf, 1, &bytesReceived, &flags, &ov, NULL);

if (result == SOCKET_ERROR && WSAGetLastError() == WSA_IO_PENDING) {
    // Operation is in progress
}
```

4. **Wait for completion**:

```cpp
DWORD transferred;
GetOverlappedResult(sock, &ov, &transferred, TRUE);  // TRUE = wait
```

---

## 📌 Advantages

* **Non-blocking without polling**
* Efficient for **handling many sockets**
* Works well with **event loops** or **completion ports**
* Reduces the need for multithreading

---

## ⚠️ Challenges

* More **complex to implement**
* Requires **extra care with memory and synchronization**
* Less intuitive than blocking I/O

---

## 📝 Summary

| Feature                 | Overlapped I/O                                |
| ----------------------- | --------------------------------------------- |
| Used for                | Asynchronous send/receive                     |
| Returns immediately     | ✅ Yes                                         |
| Requires special socket | ✅ Yes (`WSA_FLAG_OVERLAPPED`)                 |
| Wait for completion     | Events, callbacks, or `GetOverlappedResult()` |
| Performance             | Excellent for high concurrency                |
Perfect — here's a clear **theoretical explanation** of **Asynchronous I/O** and **Non-Blocking I/O in Winsock**, suitable for exams, reports, or interviews:

---

## 🔹 Asynchronous I/O in Winsock

### 🔸 Definition:

Asynchronous I/O allows network operations (like sending and receiving data) to start and return immediately **without waiting for the operation to complete**. The completion is handled later via an event, callback, or polling mechanism.

### 🔸 How It Works:

* You use **overlapped I/O** functions such as `WSARecv()` or `WSASend()`.
* These functions accept an `OVERLAPPED` structure, which contains info used to track I/O.
* When the I/O starts successfully, it returns immediately with `WSA_IO_PENDING`.
* You wait for completion using:

  * `GetOverlappedResult()`
  * Event objects (`WSAEventSelect`, `WSAWaitForMultipleEvents`)
  * Completion routines or I/O Completion Ports (IOCP) for high-performance servers.

### 🔸 Advantages:

* Scales well for **many concurrent sockets**.
* Ideal for **high-performance, multi-threaded** or **event-driven** servers.
* Uses fewer threads because sockets don’t block.

### 🔸 Disadvantages:

* More complex to implement.
* Requires careful synchronization and memory handling.

---

## 🔹 Non-Blocking I/O in Winsock

### 🔸 Definition:

Non-blocking I/O means that when a socket operation is attempted (e.g., `recv()` or `send()`), it returns immediately. If the operation **cannot be completed immediately**, it fails with `WSAEWOULDBLOCK`.

### 🔸 How It Works:

* You enable non-blocking mode using `ioctlsocket()` with `FIONBIO`.
* When calling `recv()` or `send()`, you must check for `WSAEWOULDBLOCK`.
* You typically use a **loop or polling mechanism** (like `select()` or `WSAPoll()`) to check when sockets are ready.

### 🔸 Advantages:

* Simple to implement.
* Works well for small applications and quick socket tasks.

### 🔸 Disadvantages:

* Not efficient for large-scale applications (CPU waste via polling).
* Manual handling of retries, buffers, and state management.

---

## 🔍 Key Differences: Asynchronous vs. Non-Blocking I/O

| Feature              | **Asynchronous I/O**                              | **Non-Blocking I/O**                         |
| -------------------- | ------------------------------------------------- | -------------------------------------------- |
| Function style       | `WSARecv()`, `WSASend()` with `OVERLAPPED`        | Regular `recv()`, `send()` with `FIONBIO`    |
| Returns immediately? | Yes                                               | Yes                                          |
| Completion method    | Via events, callbacks, or `GetOverlappedResult()` | Manually check until `WSAEWOULDBLOCK` clears |
| Best for             | High-performance servers                          | Simple apps or manual polling                |
| Complexity           | High                                              | Low                                          |
| Threads used         | Fewer (with events)                               | Can require more threads or busy wait        |

---

## 📝 Summary

* **Asynchronous I/O** is **event-driven**, scalable, and efficient but complex.
* **Non-blocking I/O** is **manual and polling-based**, simpler but less scalable.
* Both approaches let you avoid the default blocking behavior of sockets.
* Winsock supports both models — choose based on your application needs.

---


Here is the **syntax** and **usage** of the `WSAGetLastError()` function in Winsock:

---

## ✅ `WSAGetLastError()` – Function to Retrieve Last Error

### 🔹 **Syntax:**

```cpp
int WSAGetLastError(void);
```

---

### 🔹 **Description:**

* Returns the **last error code** that occurred from a Winsock function.
* Must be called **immediately after** the function that failed, **before any other Winsock call**.
* Returns an integer error code (e.g., `10061`, `10054`, etc.).

---

### 🔹 **Common Usage:**

```cpp
int result = connect(sock, (SOCKADDR*)&addr, sizeof(addr));
if (result == SOCKET_ERROR) {
    int errorCode = WSAGetLastError();
    // Handle based on errorCode
}
```

---

### 🔹 **Example Error Codes Returned:**

| Code  | Macro             | Meaning                  |
| ----- | ----------------- | ------------------------ |
| 10035 | `WSAEWOULDBLOCK`  | Operation would block    |
| 10061 | `WSAECONNREFUSED` | Connection refused       |
| 10060 | `WSAETIMEDOUT`    | Connection timed out     |
| 10054 | `WSAECONNRESET`   | Connection reset by peer |

---

Here is a list of **Winsock error handling functions and constants**, including **syntax-only** and **what each one is for**:

---

## ✅ Winsock Error Handling Functions (with Syntax)

### 🔹 `WSAGetLastError()`

```cpp
int WSAGetLastError(void);
```

* Retrieves the error code from the last failed Winsock call.

---

### 🔹 `WSASetLastError()`

```cpp
void WSASetLastError(int iError);
```

* Manually sets the error code (rarely used in application code).

---

### 🔹 `FormatMessage()` (to get readable error message)

```cpp
FormatMessage(
  DWORD dwFlags,
  LPCVOID lpSource,
  DWORD dwMessageId,
  DWORD dwLanguageId,
  LPTSTR lpBuffer,
  DWORD nSize,
  va_list *Arguments
);
```

---

## ❗ Common Winsock Error Codes (for `WSAGetLastError()`)

| **Code** | **Macro**         | **Meaning**                               |
| -------- | ----------------- | ----------------------------------------- |
| 10035    | `WSAEWOULDBLOCK`  | Operation would block (non-blocking mode) |
| 10036    | `WSAEINPROGRESS`  | Operation already in progress             |
| 10053    | `WSAECONNABORTED` | Connection aborted                        |
| 10054    | `WSAECONNRESET`   | Connection reset by peer                  |
| 10060    | `WSAETIMEDOUT`    | Connection timed out                      |
| 10061    | `WSAECONNREFUSED` | Connection refused                        |
| 10013    | `WSAEACCES`       | Permission denied                         |
| 10024    | `WSAEMFILE`       | Too many open sockets                     |

---

### 🧪 Basic Usage Example

```cpp
if (send(sock, data, len, 0) == SOCKET_ERROR) {
    int err = WSAGetLastError();
    if (err == WSAEWOULDBLOCK) {
        // Try again later
    } else {
        // Handle other errors
    }
}
```

## 🔷 1. `WSAEventSelect()` – Event-Based Notification

### ✅ **Purpose:**

Associates a **socket with an event object** to receive network event notifications (e.g., `FD_READ`, `FD_WRITE`).

### ✅ **Syntax:**

```cpp
int WSAEventSelect(
  SOCKET s,
  WSAEVENT hEventObject,
  long lNetworkEvents
);
```

### ✅ **Usage Steps:**

1. Create socket.
2. Create event: `WSACreateEvent()`.
3. Call `WSAEventSelect()`.
4. Use `WSAWaitForMultipleEvents()` to wait for socket events.
5. Call `WSAEnumNetworkEvents()` to identify the triggered event.

### ✅ **Example Events:**

* `FD_READ` – Data available to read
* `FD_WRITE` – Ready to write
* `FD_ACCEPT` – Incoming connection
* `FD_CLOSE` – Connection closed

---

## 🔶 2. `WSAPoll()` – Polling Multiple Sockets (Like `poll()` in Linux)

### ✅ **Purpose:**

Efficiently checks one or more sockets to see if they’re ready for reading, writing, or if they’ve encountered an error.

### ✅ **Syntax:**

```cpp
int WSAPoll(
  LPWSAPOLLFD fdArray,
  ULONG fds,
  INT timeout
);
```

### ✅ **Structure:**

```cpp
typedef struct _WSAPOLLFD {
  SOCKET fd;       // Socket handle
  SHORT events;    // Requested events (e.g., POLLRDNORM)
  SHORT revents;   // Resulting events
} WSAPOLLFD, *PWSAPOLLFD;
```

### ✅ **Event Flags:**

* `POLLRDNORM` – Ready for reading
* `POLLWRNORM` – Ready for writing
* `POLLERR` – Error occurred
* `POLLHUP` – Hang up detected

### ✅ **Return Value:**

* `> 0` — number of sockets with events
* `0` — timeout expired
* `< 0` — error occurred

---

## 🧠 When to Use Which?

| Feature           | `WSAEventSelect()`              | `WSAPoll()`                   |
| ----------------- | ------------------------------- | ----------------------------- |
| Style             | Event-driven                    | Polling-based                 |
| Thread-safe       | No (per-socket event)           | Yes                           |
| Socket count      | Scalable (but more setup)       | Good for small to medium sets |
| Overhead          | More complex (event + callback) | Simpler to implement          |
| Preferred in GUIs | ✅ (Windows message-based apps)  | ❌                             |

---