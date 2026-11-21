🏠 [Home](Home) › **4 · Services**

# 4 · Services

Topics broadcast data continuously. Sometimes you need something different: **ask** a node to do something and **wait for the answer**. That is a **service**.

**In this module you will create the package `ras_services` with:**

| File | Executable | What it does |
|------|------------|--------------|
| `sum_server.py` | `sum_server` | Offers the service `/add_two_ints`: receives `a` and `b`, answers `a + b` |
| `sum_client.py` | `sum_client` | Reads two numbers from the command line, calls the service and prints the result |

```mermaid
sequenceDiagram
    participant C as sum_client
    participant S as sum_server
    C->>S: request {a: 23, b: 40}
    Note right of S: add_two_ints_callback()<br/>sum = a + b
    S-->>C: response {sum: 63}
```

## Pages

1. [Theory: services and `.srv` files](service_theory)
2. [Writing a service server](service_server)
3. [Writing a service client](service_client)
4. [Register, build and run](service_integration)
5. 📝 [Services activity](service_activity)

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 Topics Activity](activity_topic) | [4 · Services](service_index) | [Services Theory](service_theory) |
