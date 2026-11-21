🏠 [Home](Home) › [4 · Services](service_index) › **Service Server**

# 4 · Writing a Service Server

The **server** offers the service and does the work: it receives the request, computes the response and returns it.

## 1. Create the package

```bash
cd ~/ras_ws/src
ros2 pkg create ras_services --build-type ament_python --license Apache-2.0 \
  --dependencies rclpy example_interfaces std_srvs turtlesim
```

| Dependency | Why |
|------------|-----|
| `example_interfaces` | Contains `AddTwoInts`, the service type we use |
| `std_srvs` | `Empty`, `SetBool`, `Trigger` — for the activity |
| `turtlesim` | turtlesim services (`Spawn`, `SetPen`…) — for the activity |

```text
ras_ws/src/ras_services/
├── package.xml
├── setup.py
└── ras_services/
    ├── __init__.py
    ├── sum_server.py     ← this page
    └── sum_client.py     ← next page
```

---

## 2. The server, step by step

### Step 1 — Imports

```python
import rclpy
from example_interfaces.srv import AddTwoInts    # .srv, not .msg
```

### Step 2 — The callback: receives a request, returns a response

```python
def add_two_ints_callback(request, response):
    global node
    response.sum = request.a + request.b
    node.get_logger().info(f'Request: {request.a} + {request.b} = {response.sum}')
    return response
```

ROS 2 calls this function **every time a client calls the service**, and gives it two objects:

| Parameter | Contents |
|-----------|----------|
| `request` | What the client sent: `request.a`, `request.b` |
| `response` | An empty response: you fill `response.sum` |

> ⚠️ The callback **must `return response`**. If you forget it, the client receives nothing and shows an error.

### Step 3 — Create the service

```python
node.create_service(AddTwoInts, 'add_two_ints', add_two_ints_callback)
```

| Argument | Meaning |
|----------|---------|
| `AddTwoInts` | Service type |
| `'add_two_ints'` | Service name (it becomes `/add_two_ints`) |
| `add_two_ints_callback` | The function that answers |

### Step 4 — Spin

```python
rclpy.spin(node)
```

The server waits for requests forever (until Ctrl+C). Without `spin`, it could never answer.

---

## 3. Full code — `sum_server.py`

<!-- code: ras_services/ras_services/sum_server.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from example_interfaces.srv import AddTwoInts

node = None


def add_two_ints_callback(request, response):
    # Runs every time a client calls the service
    global node
    response.sum = request.a + request.b
    node.get_logger().info(f'Request: {request.a} + {request.b} = {response.sum}')
    return response                         # the response goes back to the client


def main():
    global node
    rclpy.init()
    node = rclpy.create_node('add_two_ints_server')
    node.create_service(AddTwoInts, 'add_two_ints', add_two_ints_callback)
    node.get_logger().info('Service server ready: /add_two_ints')

    try:
        rclpy.spin(node)                    # wait for requests
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

## 4. Try it before writing the client

You can already test the server from the terminal. Register it in `setup.py` as shown in [Register, build and run](service_integration) (only the `sum_server` line for now), build, and:

```bash
# Terminal 1
ros2 run ras_services sum_server
# Terminal 2
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 2, b: 3}"
```

```text
requester: making request: example_interfaces.srv.AddTwoInts_Request(a=2, b=3)

response:
example_interfaces.srv.AddTwoInts_Response(sum=5)
```

Next: a **client** written in Python.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Services Theory](service_theory) | [4 · Services](service_index) | [Service Client](service_client) |
