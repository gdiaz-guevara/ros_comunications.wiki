🏠 [Home](Home) › [4 · Services](service_index) › **Services Theory**

# 4 · Services — Theory

## 1. What is a service?

A **service** connects two nodes with a **request → response** exchange:

- the **client** sends a **request** and waits;
- the **server** receives it, does the work in a callback, and sends back **one response**.

> 💡 Analogy: a **phone call**. You call (request), the other person answers (response), the call ends. A topic, instead, is a radio station that never stops broadcasting.

### Topic or service?

| | Topic | Service |
|-|-------|---------|
| Direction | One‑way: publisher → subscribers | Two‑way: request → response |
| Rhythm | Continuous stream | Only when someone asks |
| Who receives | Every subscriber | Only the client that asked |
| Waits for an answer? | No | Yes |
| Typical use | Sensor data, velocity commands, robot state | Do a calculation, reset, change a mode, spawn an object, save a map |
| turtlesim example | `/turtle1/cmd_vel`, `/turtle1/pose` | `/spawn`, `/reset`, `/turtle1/set_pen` |

**Rule of thumb:** if the data is produced **all the time**, use a topic. If it is an **event** that needs a confirmation or a result, use a service.

> ⚠️ A service should answer **fast**. For long tasks (move an arm for 10 s, navigate to a point) ROS 2 uses **actions**, which also give progress feedback (not covered in this course).

---

## 2. Service types and `.srv` files

Every service has a **type**, defined in a `.srv` file with two parts separated by `---`:

```text
# example_interfaces/srv/AddTwoInts
int64 a        # ┐ REQUEST: what the client sends
int64 b        # ┘
---
int64 sum      # ← RESPONSE: what the server answers
```

See it with:

```bash
ros2 interface show example_interfaces/srv/AddTwoInts
```

In Python, each service type gives you two classes: `AddTwoInts.Request` (fields `a`, `b`) and `AddTwoInts.Response` (field `sum`).

Common service types:

| Package | Types | Use |
|---------|-------|-----|
| `std_srvs` | `Empty`, `Trigger`, `SetBool` | Do something / turn something on or off |
| `example_interfaces` | `AddTwoInts`… | Examples (the one we use) |
| `turtlesim` | `Spawn`, `Kill`, `SetPen`, `TeleportAbsolute` | Control turtlesim |
| Others | Navigation, MoveIt, maps… | Each package defines its own |

```bash
ros2 interface show std_srvs/srv/SetBool
```

```text
bool data # e.g. for hardware enabling / disabling
---
bool success   # indicate successful run of triggered service
string message # informational, e.g. for error messages
```

---

## 3. Calling a service from the terminal

You already did it in [module 1](ROS-Environments#34-services):

```bash
ros2 service list                     # which services exist
ros2 service type /spawn              # its type
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.0, name: 'turtle2'}"
```

In the next pages you will write the **server** and the **client** yourself.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Services Overview](service_index) | [4 · Services](service_index) | [Service Server](service_server) |
