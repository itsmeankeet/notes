# 📘 **Overview of UNIX Operating System and Network Administration**

---

## 🔹 **1. Overview of UNIX Operating System**

### ✅ What is UNIX?

UNIX is a **multi-user, multitasking**, and **portable** operating system designed for flexibility, security, and power. It is widely used in servers, networking environments, and enterprise systems.

### ✅ Key Features:

* **Multi-user**: Multiple users can access the system simultaneously.
* **Multitasking**: Can run multiple programs at once.
* **Security**: Strong file permissions and user controls.
* **Portability**: Can run on various hardware platforms.
* **Command-line Interface (CLI)**: Powerful text-based operations.

### ✅ Components of UNIX:

* **Kernel** – Core of the OS; manages hardware and system calls.
* **Shell** – Interface between the user and kernel.
* **File System** – Hierarchical structure for organizing files.
* **Utilities** – Tools for managing files, processes, networking, etc.

---

# 📘 **UNIX Network Programming Structures – With Descriptions & Syntax**

---

## ✅ **1. Generic Socket – `struct sockaddr`**

### 📌 **Description:**

This is the **base structure** used by all socket address types. Most system calls like `bind()`, `connect()`, and `accept()` expect a pointer to this generic structure, which is then typecasted from specific structures like `sockaddr_in` or `sockaddr_un`.

### 🔧 **Syntax:**

```c
struct sockaddr {
    unsigned short sa_family;   // Address family (AF_INET, AF_UNIX, etc.)
    char sa_data[14];           // Protocol-specific address data
};
```

> 🧠 Used mainly for type compatibility.

---

## ✅ **2. IPv4 Socket – `struct sockaddr_in`**

### 📌 **Description:**

This is used for **IPv4 communication**. It contains fields for IP address and port number, and is typically used with **AF\_INET**.

### 🔧 **Syntax:**

```c
struct sockaddr_in {
    short sin_family;           // Address family (AF_INET)
    unsigned short sin_port;    // Port number (use htons())
    struct in_addr sin_addr;    // IPv4 address (use inet_addr() or inet_pton())
    char sin_zero[8];           // Padding (unused)
};
```

> Example usage:

```c
struct sockaddr_in server;
server.sin_family = AF_INET;
server.sin_port = htons(8080);
server.sin_addr.s_addr = inet_addr("127.0.0.1");
```

---

## ✅ **3. IPv6 Socket – `struct sockaddr_in6`**

### 📌 **Description:**

Used for **IPv6 communication**, this structure is similar to `sockaddr_in` but supports 128-bit IP addresses and additional features.

### 🔧 **Syntax:**

```c
struct sockaddr_in6 {
    u_int16_t sin6_family;     // Address family (AF_INET6)
    u_int16_t sin6_port;       // Port number
    u_int32_t sin6_flowinfo;   // Flow information
    struct in6_addr sin6_addr; // IPv6 address
    u_int32_t sin6_scope_id;   // Scope ID
};
```

> Example:

```c
struct sockaddr_in6 addr6;
addr6.sin6_family = AF_INET6;
addr6.sin6_port = htons(8080);
inet_pton(AF_INET6, "::1", &addr6.sin6_addr);
```

---

## ✅ **4. UNIX Domain Socket – `struct sockaddr_un`**

### 📌 **Description:**

This is used for **local inter-process communication (IPC)** on the same machine. It uses a file path instead of IP and port.

### 🔧 **Syntax:**

```c
struct sockaddr_un {
    sa_family_t sun_family;     // Address family (AF_UNIX)
    char sun_path[108];         // Path to socket file
};
```

> Example:

```c
struct sockaddr_un addr;
addr.sun_family = AF_UNIX;
strcpy(addr.sun_path, "/tmp/mysocket");
```

---

## ✅ **5. Socket Storage – `struct sockaddr_storage`**

### 📌 **Description:**

This structure is large enough to store **any socket address** (IPv4, IPv6, UNIX), making it ideal for generic socket functions.

### 🔧 **Syntax:**

```c
struct sockaddr_storage {
    sa_family_t ss_family;      // Address family
    char __ss_padding[128 - sizeof(sa_family_t)];
    // Internal alignment for other structures
};
```

> Used when writing code that should work with both IPv4 and IPv6.

---

## 🧠 **Tip for Exams:**

* Always mention `AF_INET` for IPv4, `AF_INET6` for IPv6, and `AF_UNIX` for UNIX domain.
* Use `htons()` for port numbers and `inet_pton()` for IP conversion.

---

# 📊 **Comparison Table of Socket Address Structures**

| Feature / Structure  | `sockaddr` (Generic)    | `sockaddr_in` (IPv4)     | `sockaddr_in6` (IPv6)    | `sockaddr_un` (UNIX)         | `sockaddr_storage` (Generic Storage) |
| -------------------- | ----------------------- | ------------------------ | ------------------------ | ---------------------------- | ------------------------------------ |
| **Purpose**          | Generic base for all    | For IPv4 network sockets | For IPv6 network sockets | For local IPC via filesystem | Storage for any socket type          |
| **Address Family**   | `sa_family`             | `AF_INET`                | `AF_INET6`               | `AF_UNIX`                    | Supports all (e.g., AF\_INET, etc.)  |
| **Used In**          | `bind()`, `connect()`   | TCP/UDP (IPv4)           | TCP/UDP (IPv6)           | UNIX domain sockets          | Generic network code (IPv4/IPv6)     |
| **IP Address Field** | `sa_data[14]` (generic) | `sin_addr`               | `sin6_addr`              | ❌ (uses path)                | Depends on casted structure          |
| **Port Field**       | Not available           | `sin_port`               | `sin6_port`              | ❌                            | Depends on casted structure          |
| **Path Field**       | ❌                       | ❌                        | ❌                        | `sun_path`                   | ❌                                    |
| **Size**             | Small                   | \~16 bytes               | \~28 bytes               | \~110 bytes                  | \~128 bytes                          |
| **Used With**        | All socket types (cast) | `socket(AF_INET, ...)`   | `socket(AF_INET6, ...)`  | `socket(AF_UNIX, ...)`       | Generic accept/recvfrom buffers      |

---

# 📘 **Value, Result, and Arguments in UNIX Network System Calls**

---

## ✅ **1. Value**

The **value** is the return value of a system call or function — it tells whether the operation was successful or failed.

### 📌 Examples:

| Function    | Return Value (Value)                            |
| ----------- | ----------------------------------------------- |
| `socket()`  | Returns socket descriptor (int), or -1 on error |
| `connect()` | Returns 0 on success, -1 on error               |
| `accept()`  | Returns new socket descriptor, or -1 on error   |

---

## ✅ **2. Result**

The **result** refers to what happens **as a result** of the function — i.e., the effect or action performed.

### 📌 Examples:

| Function   | Result (Effect)                                 |
| ---------- | ----------------------------------------------- |
| `socket()` | Creates a new socket                            |
| `bind()`   | Assigns address to socket                       |
| `listen()` | Puts socket in passive mode to wait for clients |
| `accept()` | Accepts incoming client connection              |

---

## ✅ **3. Arguments**

These are the **input values** passed to the function or system call to control how it behaves.

### 📌 Examples:

| Function    | Arguments                                                  |
| ----------- | ---------------------------------------------------------- |
| `socket()`  | `int domain`, `int type`, `int protocol`                   |
| `bind()`    | `int sockfd`, `struct sockaddr *addr`, `socklen_t len`     |
| `connect()` | `int sockfd`, `struct sockaddr *addr`, `socklen_t len`     |
| `send()`    | `int sockfd`, `const void *buf`, `size_t len`, `int flags` |

---

## 📌 Summary Table

| Term          | Meaning                           | Example (`socket()`)                                    |
| ------------- | --------------------------------- | ------------------------------------------------------- |
| **Value**     | What the function **returns**     | `int sockfd = socket(...);` → returns socket descriptor |
| **Result**    | What the function **does**        | Creates a socket in memory                              |
| **Arguments** | What you **pass** to the function | `(AF_INET, SOCK_STREAM, 0)`                             |

---

# 📘 **Byte Ordering and Manipulation Functions**

---

## 🔹 **1. What is Byte Ordering?**

**Byte ordering**, or **endianness**, refers to the order in which bytes are stored or transmitted. There are two types:

| Type              | Description                        |
| ----------------- | ---------------------------------- |
| **Big Endian**    | Most significant byte (MSB) first  |
| **Little Endian** | Least significant byte (LSB) first |

---

### 🧠 **Why is this important in networking?**

Network protocols (like TCP/IP) use **Big Endian format**, also called **Network Byte Order**. However, many computers (like x86) use **Little Endian**, so we need to **convert between host and network byte orders** when communicating over a network.

---

## 🔹 **2. Conversion Functions (Byte Ordering Functions)**

These functions convert values between **host byte order** and **network byte order**:

| Function  | Purpose                        |
| --------- | ------------------------------ |
| `htons()` | Host to Network Short (16-bit) |
| `htonl()` | Host to Network Long (32-bit)  |
| `ntohs()` | Network to Host Short (16-bit) |
| `ntohl()` | Network to Host Long (32-bit)  |

### 🔧 **Syntax Example (C):**

```c
uint16_t port = htons(8080);      // Convert port number to network byte order
uint32_t ip   = htonl(0x7F000001); // Convert IP (127.0.0.1) to network order
```

> These functions are defined in `<arpa/inet.h>` or `<netinet/in.h>`

---

## 🔹 **3. Byte Manipulation Functions**

These are used for converting between **IP addresses** in string and binary format:

| Function      | Purpose                                  |
| ------------- | ---------------------------------------- |
| `inet_addr()` | Converts IPv4 string to 32-bit binary    |
| `inet_ntoa()` | Converts binary IP to string             |
| `inet_pton()` | Converts IP (IPv4/IPv6) string to binary |
| `inet_ntop()` | Converts binary IP to string (IPv4/IPv6) |

---

### 🔧 **Syntax Examples:**

```c
// IPv4 string to binary
inet_pton(AF_INET, "192.168.1.1", &addr.sin_addr);

// IPv4 binary to string
char str[INET_ADDRSTRLEN];
inet_ntop(AF_INET, &addr.sin_addr, str, INET_ADDRSTRLEN);
```

---

## 📌 Summary Table

| Type          | Function      | Use Case                      |
| ------------- | ------------- | ----------------------------- |
| Byte Ordering | `htons()`     | Convert port to network order |
| Byte Ordering | `ntohl()`     | Convert IP from network order |
| IP Conversion | `inet_pton()` | Convert IP string → binary    |
| IP Conversion | `inet_ntop()` | Convert IP binary → string    |

---

# 📘 **Hostname and Network Name Lookups in UNIX**

---

## 🔹 **1. Hostname and Network Names**

* A **hostname** is a human-readable name for a device on a network (e.g., `www.google.com`).
* A **network name** represents a **network ID**, such as `192.168.1.0` with a netmask.
* Both names are resolved to IP addresses or network numbers using lookup functions.

---

## 🔹 **2. Hostname Lookup Functions**

### ✅ **`gethostbyname()`**

* Resolves a hostname to an IPv4 address.

```c
struct hostent *gethostbyname(const char *hostname);
```

---

### ✅ **`getaddrinfo()`**

* Modern function to resolve hostnames and services (supports IPv4 & IPv6).

```c
int getaddrinfo(const char *node, const char *service,
                const struct addrinfo *hints,
                struct addrinfo **res);
```

---

### ✅ **`gethostbyaddr()`**

* Performs reverse lookup: IP address → Hostname.

```c
struct hostent *gethostbyaddr(const void *addr, socklen_t len, int type);
```

---

## 🔹 **3. Network Name Lookup Functions**

These are used to translate **network names to network numbers** (and vice versa).

---

### ✅ **`getnetbyname()`**

* Resolves a network **name** to its corresponding network number.

```c
struct netent *getnetbyname(const char *name);
```

> Example:

```c
struct netent *net = getnetbyname("loopback");
```

---

### ✅ **`getnetbyaddr()`**

* Resolves a **network number** to its corresponding network name.

```c
struct netent *getnetbyaddr(uint32_t net, int type);
```

> Example:

```c
struct netent *net = getnetbyaddr(inet_network("127.0.0.0"), AF_INET);
```

---

### ✅ **`struct netent` Definition:**

```c
struct netent {
    char  *n_name;     // Official network name
    char **n_aliases;  // Alias list
    int    n_addrtype; // Address type (e.g., AF_INET)
    uint32_t n_net;    // Network number
};
```

---

## 📌 **Summary Table**

| Function          | Purpose                       | Direction           |
| ----------------- | ----------------------------- | ------------------- |
| `gethostbyname()` | Hostname → IP address         | Forward             |
| `gethostbyaddr()` | IP address → Hostname         | Reverse             |
| `getaddrinfo()`   | Hostname/service → addr info  | Forward (IPv4/IPv6) |
| `getnetbyname()`  | Network name → Network number | Forward (Network)   |
| `getnetbyaddr()`  | Network number → Network name | Reverse (Network)   |

---

## 🔹 **System Files Used**

| File                 | Role                               |
| -------------------- | ---------------------------------- |
| `/etc/hosts`         | Static hostname → IP resolution    |
| `/etc/networks`      | Network name → number resolution   |
| `/etc/resolv.conf`   | DNS server configuration           |
| `/etc/nsswitch.conf` | Order of lookup (files, dns, etc.) |

---

# 📘 **Basic Socket System Calls in UNIX**

---

## 🔹 **1. Overview**

In UNIX network programming, **socket system calls** are used to create, bind, connect, send, receive, and close sockets for communication between processes across a network.

These system calls are essential for **client-server architecture**.

---

# 📘 **All Basic TCP Socket Functions (with Description)**

---

### ✅ **1. `socket()`**

```c
int socket(int domain, int type, int protocol);
```

🟢 **Creates** a new socket.

---

### ✅ **2. `bind()`**

```c
int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

🟢 **Assigns** a local IP address and port number to the socket.

---

### ✅ **3. `listen()`**

```c
int listen(int sockfd, int backlog);
```

🟢 **Marks** the socket as passive to accept incoming connections.

---

### ✅ **4. `accept()`**

```c
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```

🟢 **Accepts** a new connection from a client and returns a new socket.

---

### ✅ **5. `connect()`**

```c
int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

🟢 **Establishes** a connection to the server (used by client).

---

### ✅ **6. `send()`**

```c
ssize_t send(int sockfd, const void *buf, size_t len, int flags);
```

🟢 **Sends** data to the connected socket.

---

### ✅ **7. `recv()`**

```c
ssize_t recv(int sockfd, void *buf, size_t len, int flags);
```

🟢 **Receives** data from the connected socket.

---

### ✅ **8. `write()`**

```c
ssize_t write(int fd, const void *buf, size_t count);
```

🟢 Writes data to a file/socket (alternate to `send()`).

---

### ✅ **9. `read()`**

```c
ssize_t read(int fd, void *buf, size_t count);
```

🟢 Reads data from a file/socket (alternate to `recv()`).

---

### ✅ **10. `close()`**

```c
int close(int sockfd);
```

🟢 **Closes** the socket and releases its resources.

---

### ✅ **11. `setsockopt()` (optional but important)**

```c
int setsockopt(int sockfd, int level, int optname, const void *optval, socklen_t optlen);
```

🟢 **Modifies** socket options (e.g., reuse address with `SO_REUSEADDR`).

---

# 📘 **UNIX Domain Socket**

---

## 🔹 **1. What is a UNIX Domain Socket?**

A **UNIX domain socket** (also called **local socket**) is a communication mechanism that allows **inter-process communication (IPC)** on the **same host (machine)**.

Unlike TCP/IP sockets which use IP addresses and ports, UNIX domain sockets use **file system paths** to establish communication between processes.

---

## 🔹 **2. Key Features**

| Feature           | Description                                     |
| ----------------- | ----------------------------------------------- |
| **Local-only**    | Works only between processes on the same system |
| **Faster**        | Bypasses network stack → faster than TCP/UDP    |
| **File-based**    | Uses pathname like `/tmp/mysocket`              |
| **Socket family** | Uses `AF_UNIX` or `AF_LOCAL`                    |
| **Supports**      | `SOCK_STREAM`, `SOCK_DGRAM`, `SOCK_SEQPACKET`   |

---

## 🔹 **3. Structure Used**

```c
struct sockaddr_un {
    sa_family_t sun_family;      // AF_UNIX
    char sun_path[108];          // Pathname to socket file
};
```

---

## 🔹 **4. System Calls Used**

| Call            | Purpose                                    |
| --------------- | ------------------------------------------ |
| `socket()`      | Create UNIX domain socket                  |
| `bind()`        | Bind socket to file system path            |
| `listen()`      | Prepare to accept connections (for stream) |
| `accept()`      | Accept connection                          |
| `connect()`     | Connect to a UNIX socket                   |
| `send()/recv()` | Send or receive data                       |
| `close()`       | Close the socket                           |

---

## 🔹 **5. Syntax Example (C-style)**

### Server:

```c
int sockfd = socket(AF_UNIX, SOCK_STREAM, 0);
struct sockaddr_un addr;
addr.sun_family = AF_UNIX;
strcpy(addr.sun_path, "/tmp/mysocket");

bind(sockfd, (struct sockaddr*)&addr, sizeof(addr));
listen(sockfd, 5);
int clientfd = accept(sockfd, NULL, NULL);
```

### Client:

```c
int sockfd = socket(AF_UNIX, SOCK_STREAM, 0);
struct sockaddr_un addr;
addr.sun_family = AF_UNIX;
strcpy(addr.sun_path, "/tmp/mysocket");

connect(sockfd, (struct sockaddr*)&addr, sizeof(addr));
```

---

## ✅ **Use Cases**

* Communication between daemons and user apps
* Local IPC for services like `X Window System`, `Docker`, or `systemd`
* Connecting frontend servers (e.g., Nginx) to backend services (e.g., PHP-FPM)

---

## 📌 Summary

| Property    | UNIX Domain Socket                |
| ----------- | --------------------------------- |
| Scope       | Same machine only                 |
| Addressing  | File system path                  |
| Protocol    | `AF_UNIX`, `SOCK_STREAM`          |
| Performance | Faster than TCP/IP sockets        |
| Use Case    | Local inter-process communication |

---
# 📘 **Daemon Process in UNIX**

---

## 🔹 **1. What is a Daemon?**

A **daemon** is a **background process** in UNIX or Linux systems that runs **independently of user sessions** and provides **system-wide services** such as logging, networking, scheduling, or printing.

### ✅ Common daemon examples:

* `sshd` – Secure shell server
* `cron` – Scheduler
* `httpd` – Web server
* `syslogd` – System logging

---

## 🔹 **2. Characteristics of a Daemon Process**

| Property                          | Description                                   |
| --------------------------------- | --------------------------------------------- |
| **Runs in background**            | Detaches from terminal and runs independently |
| **No controlling terminal**       | Not affected by terminal I/O or signals       |
| **Usually long-lived**            | Runs continuously until system shutdown       |
| **Parent is `init` or `systemd`** | Adopted by PID 1 after forking                |
| **Logs to system log**            | Uses `syslog()` or log files for output       |

---

## 🔹 **3. Steps to Create a Daemon Process**

A typical C program follows these steps to become a daemon:

### 🔧 **Steps:**

1. **Fork a child** and exit parent – so child is not a process group leader
2. **Call `setsid()`** – create a new session and detach from terminal
3. **Change working directory** – usually to `/` to avoid locking directories
4. **Set file mode creation mask (`umask`)** – reset to control permissions
5. **Close file descriptors** – stdin, stdout, stderr
6. **(Optional)** – Redirect standard I/O to `/dev/null` or a log file

---

### ✅ Sample Code (Structure only):

```c
pid_t pid = fork();
if (pid > 0) exit(0);      // Parent exits

setsid();                  // Become session leader
chdir("/");                // Change working dir
umask(0);                  // Reset file permission mask

close(STDIN_FILENO);
close(STDOUT_FILENO);
close(STDERR_FILENO);
```

---

## 🔹 **4. Why Use Daemons?**

* To run continuously and monitor/serve system services
* To handle background tasks like logging, file sync, or networking
* To serve multiple user requests (e.g., HTTP, SSH, database)

---

## 📌 Summary

| Aspect    | Daemon Process                     |
| --------- | ---------------------------------- |
| Type      | Background service                 |
| Starts by | Forking and calling `setsid()`     |
| Terminal  | No controlling terminal            |
| Output    | Logs to system files (`/var/log/`) |
| Examples  | `cron`, `sshd`, `httpd`, `syslogd` |

---

# 📘 **Expected 7–8 Marks Questions – Chapter 2**

(*12-hour weight in 45-hour syllabus*)

| Q.No | Question                                                                                     | Probability |
| ---- | -------------------------------------------------------------------------------------------- | ----------- |
| 1    | ⭐ **Explain the steps involved in TCP socket programming for both client and server.**       | ⭐⭐⭐ High    |
| 2    | ⭐ **Describe the structure and usage of `sockaddr_in`, `sockaddr_un`, and `sockaddr_in6`.**  | ⭐⭐⭐ High    |
| 3    | ⭐ **What is byte ordering? Explain `htons()`, `ntohs()`, `inet_pton()`, `inet_ntop()` etc.** | ⭐⭐ Medium   |
| 4    | ⭐ **Describe how hostname and network name resolution is done in UNIX.**                     | ⭐⭐ Medium   |
| 5    | ⭐ **Explain the concept of passing file descriptors using UNIX domain sockets.**             | ⭐⭐⭐ High    |
| 6    | ⭐ **Describe the internal kernel-level structure for managing open files in UNIX.**          | ⭐⭐ Medium   |
| 7    | ⭐ **What is a UNIX domain socket? How is it different from TCP/UDP sockets?**                | ⭐⭐ Medium   |
| 8    | ⭐ **What is a daemon process? Explain how to convert a normal program into a daemon.**       | ⭐⭐⭐ High    |
| 9    | ⭐ **Discuss the various daemonizing techniques in UNIX.**                                    | ⭐ Medium    |

---

## 🟨 Legend:

* ⭐⭐⭐ = Very High Probability
* ⭐⭐ = Medium Probability
* ⭐ = Low/optional backup

---

