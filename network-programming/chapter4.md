### 🔄 Winsock vs UNIX Sockets

| Feature                     | **Winsock (Windows Socket API)**       | **UNIX Sockets**                            |
| --------------------------- | -------------------------------------- | ------------------------------------------- |
| **Platform**                | Windows only                           | UNIX-like systems (Linux, macOS, BSD, etc.) |
| **Origin**                  | Microsoft (based on BSD sockets)       | Developed as part of BSD UNIX               |
| **Library**                 | `<winsock2.h>`                         | `<sys/socket.h>`, `<netinet/in.h>`          |
| **Initialization Required** | Yes (`WSAStartup()`, `WSACleanup()`)   | No                                          |
| **Data Types**              | Uses `SOCKET` type                     | Uses standard file descriptors (int)        |
| **Error Handling**          | Uses `WSAGetLastError()`               | Uses `errno`                                |
| **Naming**                  | Winsock                                | POSIX Sockets / BSD Sockets                 |
| **Thread Safety**           | Thread-safe                            | Depends on implementation                   |
| **IPC Support (Domain)**    | Not as direct                          | Supports UNIX domain sockets for IPC        |
| **Compatibility**           | Requires Windows-specific handling     | Standard on most OS with minimal variation  |
| **Performance**             | Similar performance when properly used | Similar performance when properly used      |

---

### 🧠 Common Winsock Functions for Handling Blocked I/O (With Descriptions)

| **Function Name**            | **Description**                                                                   |
| ---------------------------- | --------------------------------------------------------------------------------- |
| `ioctlsocket()`              | Sets a socket to non-blocking or blocking mode. Use `FIONBIO` to toggle modes.    |
| `select()`                   | Waits for a socket to become readable, writable, or have an error (with timeout). |
| `WSAGetLastError()`          | Retrieves the last error that occurred on a socket, e.g., `WSAEWOULDBLOCK`.       |
| `WSAEventSelect()`           | Associates a socket with a Windows event object for asynchronous I/O.             |
| `WSAWaitForMultipleEvents()` | Waits for one or more event objects to be signaled.                               |
| `WSARecv()`                  | Asynchronous receive operation (can be used with overlapped I/O).                 |
| `WSASend()`                  | Asynchronous send operation (also for overlapped I/O).                            |
| `WSAPoll()`                  | Polls multiple sockets for events (read, write, error) like `poll()` in Linux.    |
| `WSAAsyncSelect()`           | Registers a socket to receive Windows messages for socket events.                 |
| `WSAStartup()`               | Initializes Winsock — must be called before any Winsock functions.                |
| `WSACleanup()`               | Cleans up Winsock usage before exiting.                                           |

---

### 📝 Special Error Codes (Checked with `WSAGetLastError()`)

| **Error Code**   | **Meaning**                                              |
| ---------------- | -------------------------------------------------------- |
| `WSAEWOULDBLOCK` | Operation would block (common with non-blocking sockets) |
| `WSAETIMEDOUT`   | Connection timed out                                     |
| `WSAECONNRESET`  | Connection reset by peer                                 |

---

### ✅ Key Asynchronous Winsock Functions (With Error Handling)

| **Function**                 | **Description**                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------ |
| `WSARecv()`                  | Starts an asynchronous (non-blocking) receive operation. Works with overlapped sockets.    |
| `WSASend()`                  | Starts an asynchronous send. Also uses `OVERLAPPED` structures.                            |
| `WSARecvFrom()`              | Like `WSARecv()`, but for datagram (UDP) sockets.                                          |
| `WSASendTo()`                | Like `WSASend()`, but sends to a specific destination (UDP).                               |
| `WSAGetLastError()`          | Returns the last error that occurred in any Winsock operation. Used right after a failure. |
| `WSA_IO_PENDING`             | Return value that means the I/O operation is in progress and will complete later.          |
| `WSAEWOULDBLOCK`             | The operation would block; retry later (common with non-blocking sockets).                 |
| `GetOverlappedResult()`      | Retrieves the result of an overlapped operation (e.g., bytes transferred).                 |
| `WSAWaitForMultipleEvents()` | Waits for overlapped events (like read/write completion).                                  |
| `WSASetLastError()`          | (Rarely used) Manually sets the last error code for a Winsock operation.                   |

---

### ⚠️ Common Error Codes (Returned by `WSAGetLastError()`)

| **Error Code**          | **Meaning**                                               |
| ----------------------- | --------------------------------------------------------- |
| `WSAEWOULDBLOCK`        | Operation would block — no data to read/write now         |
| `WSA_IO_PENDING`        | Operation is pending (will complete later asynchronously) |
| `WSA_OPERATION_ABORTED` | Operation was canceled before completing                  |
| `WSAENOTSOCK`           | The descriptor is not a socket                            |
| `WSAECONNRESET`         | Connection reset by peer                                  |
| `WSAETIMEDOUT`          | Connection timed out                                      |

---

Here’s a quick-reference table of **Winsock socket operations** (with syntax only) for essential steps like creating, binding, connecting, sending, and receiving.

---

### ✅ Winsock Socket Programming Syntax

| **Operation**          | **Syntax**                                                                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Initialize Winsock** | `WSADATA wsaData;`<br>`WSAStartup(MAKEWORD(2,2), &wsaData);`                                                                               |
| **Create Socket**      | `SOCKET sock = socket(AF_INET, SOCK_STREAM, IPPROTO_TCP);`                                                                                 |
| **Set Address**        | `cpp<br>sockaddr_in addr;<br>addr.sin_family = AF_INET;<br>addr.sin_port = htons(port);<br>addr.sin_addr.s_addr = inet_addr("127.0.0.1");` |
| **Bind Socket**        | `bind(sock, (sockaddr*)&addr, sizeof(addr));`                                                                                              |
| **Listen (Server)**    | `listen(sock, SOMAXCONN);`                                                                                                                 |
| **Accept (Server)**    | `SOCKET client = accept(sock, NULL, NULL);`                                                                                                |
| **Connect (Client)**   | `connect(sock, (sockaddr*)&addr, sizeof(addr));`                                                                                           |
| **Send Data**          | `send(sock, buffer, strlen(buffer), 0);`                                                                                                   |
| **Receive Data**       | `recv(sock, buffer, sizeof(buffer), 0);`                                                                                                   |
| **Close Socket**       | `closesocket(sock);`                                                                                                                       |
| **Cleanup Winsock**    | `WSACleanup();`                                                                                                                            |

---

Certainly! Below is the **pure syntax** of key Winsock socket operations in Windows (no examples, just function signatures):

---

### 🔧 Winsock Socket API Syntax

```cpp
// Initialize Winsock
int WSAStartup(WORD wVersionRequested, LPWSADATA lpWSAData);

// Create a socket
SOCKET socket(int af, int type, int protocol);

// Bind socket to a local address
int bind(SOCKET s, const struct sockaddr* name, int namelen);

// Listen for incoming connections
int listen(SOCKET s, int backlog);

// Accept a connection
SOCKET accept(SOCKET s, struct sockaddr* addr, int* addrlen);

// Connect to a remote socket
int connect(SOCKET s, const struct sockaddr* name, int namelen);

// Send data
int send(SOCKET s, const char* buf, int len, int flags);

// Receive data
int recv(SOCKET s, char* buf, int len, int flags);

// Close socket
int closesocket(SOCKET s);

// Clean up Winsock
int WSACleanup(void);
```

---

### ⚙️ Additional Functions for Non-Blocking/Async I/O

```cpp
// Set non-blocking mode
int ioctlsocket(SOCKET s, long cmd, u_long* argp);

// Monitor sockets for readiness
int select(int nfds, fd_set* readfds, fd_set* writefds, fd_set* exceptfds, const struct timeval* timeout);

// Get last error
int WSAGetLastError(void);
```