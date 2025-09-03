# Multi-threaded Chat Server with Group Communication

## Project Description
This folder contains a robust TCP-based chat server engineered to manage numerous simultaneous client connections. The server's multi-threaded architecture ensures non-blocking I/O and low latency. It provides a full suite of communication features, including unicast, broadcast, and group messaging, with client access controlled via a credential-based authentication mechanism.

## File structure
```bash

chat/
├── Makefile  (Compilation script)
├── users.txt (users details)
├── README.md  (Project Report)
├── client_grp.cpp (Client source code)
└── server_grp.cpp (Server source code)
```

## Instructions to Run the Code

Ensure you have a linux/MacOS system with C++ compiler and CMake installed on your system.


### Compile the server and client:

```bash
make
```

### Run the server:

```bash
./server_grp
```

### Run the client:

```bash
./client_grp
```

The program will ask for credentials. Provide a username and password combination found in the 'users.txt' file

## 🚀 Command Reference

Use these commands in the client to interact with the chat server.

| Command         | Syntax                                  | Description                               |
| --------------- | --------------------------------------- | ----------------------------------------- |
| **Message** | `/msg <username> <message>`             | Send a direct, private message to a user. |
| **Broadcast** | `/broadcast <message>`                  | Announce a message to everyone online.    |
| **Create Group** | `/create_group <group_name>`            | Forge a new chat group for your squad.    |
| **Join Group** | `/join_group <group_name>`              | Become a member of an existing group.     |
| **Group Chat** | `/group_msg <group_name> <message>`     | Send a message to a specific group.       |
| **Leave Group** | `/leave_group <group_name>`             | Exit a group you are currently in.        |
| **Disconnect** | `/exit`                                 | Log out and disconnect from the server.   |


## Core Features

This chat server is packed with features designed for a robust and interactive multi-user experience.

---

### Architecture & Performance
* **High-Performance Concurrency:** Built with a multi-threaded architecture to handle numerous simultaneous clients flawlessly, ensuring a lag-free experience for everyone.
* **Secure Authentication:** A robust username/password system protects the server. It also cleverly prevents multiple logins from the same account, ensuring each user has a single, secure session.


---

### Communication Suite
* **Flexible Messaging Options:** Users aren't limited to one type of chat. You can:
    * **Send Private Messages:** DM another user directly for a one-on-one conversation.
    * **Broadcast to Everyone:** Make server-wide announcements that reach all connected users.
    * **Chat in Groups:** Engage in topic-based discussions within dedicated groups.
* **Dynamic Group Management:** Users have full control over their social circles. You can create new groups on the fly, join existing ones, and leave whenever you wish.

---

## Design Methodology

Our server's architecture was guided by decisions focused on performance, stability, and ease of management in a concurrent environment.

---

### Threading Model
A **thread-per-client** model was adopted to ensure non-blocking communication and low latency for every user. While this approach has a higher memory footprint at scale, it greatly simplifies state management and the handling of concurrent operations.

> **Why Threads Over Processes?**
> Threads were chosen for their lightweight nature and shared memory space, which streamlines the management of shared resources like client lists and group data structures, avoiding the complexity of Inter-Process Communication (IPC).

---

### Synchronization Strategy
To prevent race conditions and ensure data integrity, we implemented a **granular locking strategy** using mutexes. Instead of a single global lock, specific mutexes protect critical shared resources: the client list (`clients_mutex`), group data (`groups_mutex`), and the active user session map (`active_users_mutex`).

This fine-grained approach enhances performance by allowing non-conflicting operations to execute in parallel, safely managing concurrent access to shared data.

---

### Data Handling and State Management
* **Message Buffer:** A **fixed 1MB buffer** is used for message transmission. This size balances the need to support reasonably large messages against the risks of excessive memory consumption and potential buffer overflow attacks.
* **Single User Session:** The server enforces a strict **one-session-per-user** policy, which is verified during the authentication process to prevent account conflicts.
* **Resource Cleanup:** Only active user information is maintained. All resources, including group memberships, are **purged immediately** upon a client's disconnection to prevent resource leaks.
* **Empty Group Pruning:** To maintain a clean state, groups are **dynamically deleted** from the server as soon as their last member leaves. The server also rejects empty messages and group names.

### 
## Implementation Details

### Key Functions

The server's logic is modularized into several key functions, each with a distinct responsibility.

| Function                      | Category                | Responsibility                                                                                             |
| ----------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| `handle_client()`             | **Connection Management** | The core function for each client thread; manages the entire connection lifecycle from auth to disconnection. |
| `broadcast_message()`         | **Messaging** | Disseminates a message to every connected client on the server.                                            |
| `send_private_message()`      | **Messaging** | Routes a private, one-to-one message to a specific user.                                                   |
| `group_message()`             | **Messaging** | Handles the logic for sending a message to all members of a designated group.                              |
| `remove_client_from_groups()` | **Resource Cleanup** | A utility function that purges a user's memberships from all groups upon their disconnection, preventing leaks. |

### Key Components

### Key Components

| User Authentication 🛡️               | Group Management 👥                  | Message System 📨                      |
| ------------------------------------ | ------------------------------------ | -------------------------------------- |
| **Storage:** Credentials are stored in a plaintext `users.txt` file for simplicity. | **Structure:** An `unordered_map` is used to efficiently store groups and their members. | **Targeting:** Messages are routed by iterating through lists of client sockets. |
| **Process:** Authentication is the mandatory first step required immediately upon connection. | **Thread Safety:** All group operations are protected by a dedicated mutex to prevent race conditions. | **Process:** The system acquires necessary locks before iterating through clients to send data safely. |
| **Rule:** The server enforces a strict **one-session-per-user** policy to prevent account conflicts. | **Notifications:** Join/leave events automatically trigger notifications to all members of the affected group. | **Reliability:** A `send_all` function ensures complete message delivery, handling partial sends and network errors. |

### Chat Server Code Flow

#### 1. <ins>Server Startup Process</ins>

##### Initialization Steps
- Loads user credentials from `users.txt`
- Creates a TCP socket
- Configures socket options
- Binds to network address
- Starts listening for connections


#### 2. <ins>Client Connection Workflow</ins>

##### Connection Acceptance
- Continuously listens for incoming client connections
- When a connection is received, creates a new thread
- Each thread runs `handle_client()` function independently



#### 3. <ins>Authentication Process</ins>

##### User Verification Steps
1. Prompt for username
2. Prompt for password
3. Validate against stored credentials
4. Check for existing active session
5. Reject if authentication fails



#### 4. <ins>Message Processing Loop</ins>

##### Command Handling Mechanism
- Receives client messages
- Parses command
- Applies appropriate action
- Uses mutex locks for thread safety


#### 5. <ins>Client Disconnection Handling</ins>

##### Resource Cleanup
- Remove client from active connections
- Clear group memberships
- Update active user status
- Close socket
- Notify other users


#### 6. <ins>Concurrency and Thread Safety</ins>

##### Synchronization Mechanisms
- `mutex` for protecting shared resources
- `lock_guard` for automatic lock management
- Separate mutexes for:
  - Client list
  - Group management
  - Active user tracking


#### 7. <ins>Error Handling Approaches</ins>

##### Error Management
- Validate user inputs
- Provide meaningful error messages
- Gracefully handle network interruptions
- Prevent unauthorized actions


#### 8. <ins>Security Considerations</ins>

##### Basic Security Measures
- Prevent multiple logins
- Simple username/password authentication
- Message size limits
- Socket error handling

