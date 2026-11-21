🏠 [Home](Home) › [4 · Services](service_index) › **📝 Services Activity**

# 📝 Activity 4 — Services

Three levels: write your own server and client, then use the services that turtlesim already offers. Write everything in your package `ras_services` and register each node in `setup.py`.

> 💡 Before using any service, check its type and fields: `ros2 service type <name>` and `ros2 interface show <type>`.

---

## Level 1 — The switch

**Goal:** use `std_srvs/srv/SetBool` to turn a robot operation **ON / OFF**.

```bash
ros2 interface show std_srvs/srv/SetBool
```

```text
bool data
---
bool success
string message
```

1. **Server** `operation_server` — offers `/operation` (`SetBool`):
   - `data == True` → logs `Operation started successfully!` and answers `success = True`, `message = 'started'`.
   - `data == False` → logs `Operation stopped safely.` and answers `success = True`, `message = 'stopped'`.
   - Bonus: if the operation is **already** in the requested state, answer `success = False` and explain it in `message` (you need a global variable that remembers the state).
2. **Client** `operation_client` — sends `True` or `False` from the command line and prints the `message` of the response.

```bash
ros2 run ras_services operation_server
ros2 run ras_services operation_client true
ros2 run ras_services operation_client false
```

💡 `sys.argv[1]` is **text**. Convert it: `request.data = (sys.argv[1] == 'true')`.

💡 Test your server first from the terminal: `ros2 service call /operation std_srvs/srv/SetBool "{data: true}"`.

---

## Level 2 — Turtle reset

**Goal:** call a service that turtlesim already offers.

1. Start turtlesim and move the turtle around with `turtle_teleop_key`.
2. Look at the available services: `ros2 service list`.
3. Write `reset_client`, a client that calls `/reset` (turtle back to the center, drawing erased) **or** `/clear` (only erases the drawing). Choose with a command‑line argument: `ros2 run ras_services reset_client clear`.
4. **Bonus:** instead of calling once, call `/clear` **every 5 seconds**, 3 times, from the same node.

💡 Both use `std_srvs/srv/Empty`: the request has no fields, so you just send `Empty.Request()`.

---

## Level 3 — Turtle choreography

**Goal:** chain **several services** in one node.

| Service | Type | Does |
|---------|------|------|
| `/spawn` | `turtlesim/srv/Spawn` | Creates a turtle at `x, y, theta` with a `name` |
| `/<name>/set_pen` | `turtlesim/srv/SetPen` | Changes the pen color `r g b`, `width`, `off` |
| `/<name>/teleport_absolute` | `turtlesim/srv/TeleportAbsolute` | Moves a turtle instantly to `x, y, theta` (drawing a line) |

Write `choreography`:

1. Spawn **3 turtles** at different positions.
2. Give each one a **different pen color**.
3. Teleport them **in sequence** to draw a figure (a triangle, a square, a star…).

💡 One client per service name. A small helper avoids repeating code:

```python
def call(client, request):
    global node
    future = client.call_async(request)
    rclpy.spin_until_future_complete(node, future)
    return future.result()
```

💡 Remember: each new turtle has its **own** services: `/turtle2/set_pen`, `/turtle2/teleport_absolute`…

**Group version:** with the same `ROS_DOMAIN_ID` as some classmates, draw a figure **together** on one turtlesim. Agree on different turtle names first: two `/spawn` calls with the same name fail.

---

## Deliverables

- Your package with `operation_server`, `operation_client`, `reset_client` and `choreography`.
- Screenshots: the terminals of level 1, turtlesim before and after level 2, and the drawing of level 3.
- Answer in your report: *why is a service (and not a topic) the right choice for the switch of level 1?*

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Register, Build & Run](service_integration) | [4 · Services](service_index) | [Timers](timer) |
