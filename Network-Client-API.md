# Network Client API

## Overview

The `client` class provides a simple and efficient UDP-based network client designed for game engines using an ECS architecture.  
It supports both **unreliable (BASIC)** and **reliable (SAFE)** message delivery over UDP.

The client runs its own networking thread and communicates asynchronously using Boost.Asio.

---

## Features

- Fully asynchronous UDP client
- Built-in reliability layer (SAFE protocol)
- Thread-safe message reception
- Automatic acknowledgment handling
- Designed for real-time game networking

---

## Protocols

| Protocol | Description |
|---------|------------------------------------------------------------|
| `BASIC` | Unreliable UDP (fire-and-forget)                           |
| `SAFE`  | Reliable UDP (TCP-like behavior with ACK & retransmission) |

---

## Class: `client`

### Constructor

```cpp
client(const std::string &ip, short port);
````

Creates and connects a client to a remote server.

#### Parameters

- `ip` – Server IPv4 address
- `port` – Server UDP port

---

### Destructor

```cpp
~client();
```

Stops the network thread and closes the socket safely.

---

### Deleted Operations

- Copy constructor
- Copy assignment
- Move constructor

The client **cannot be copied or moved**, ensuring network thread safety.

---

### Move Assignment Operator

```cpp
client &operator=(client &&other);
```

Recreates the client using the target server endpoint.

---

### send()

```cpp
void send(
    size_t id,
    uint16_t protocol,
    uint16_t type,
    uint16_t size,
    const void *data,
    uint16_t uid = 0
);
```

Sends a packet to the server.

#### Parameters

| Name       | Description                            |
| ---------- | -------------------------------------- |
| `id`       | Message or entity identifier           |
| `protocol` | `BASIC` or `SAFE`                      |
| `type`     | Message type                           |
| `size`     | Payload size (max 1024 - header)       |
| `data`     | Pointer to payload                     |
| `uid`      | SAFE acknowledgment UID (internal use) |

---

### popMessage()

```cpp
bool popMessage(data &out);
```

Retrieves the next received message.

#### Returns

- `true` if a message was available
- `false` otherwise

#### Thread Safety

Thread-safe

---

## Message Reception

Messages are received asynchronously and stored in an internal queue.
SAFE packets are automatically acknowledged.

---

## Example Usage

```cpp
client cli("127.0.0.1", 4242);
data msg;

while (cli.popMessage(msg)) {
    // Handle message
}
```

---

## Notes

- Maximum packet size: **1024 bytes**
- SAFE packets are retransmitted automatically until acknowledged
- Network thread is fully managed internally