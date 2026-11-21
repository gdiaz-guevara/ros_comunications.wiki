🏠 [Home](Home) › [4 · Services](service_index) › **Service Client**

# 4 · Writing a Service Client

The **client** sends a request and waits for the response. Ours reads the two numbers from the command line:

```bash
ros2 run ras_services sum_client 23 40
# → Result: 23 + 40 = 63
```

---

## 1. The client, step by step

### Step 1 — Imports

```python
import sys                                    # to read the command-line arguments
import rclpy
from example_interfaces.srv import AddTwoInts
```

### Step 2 — Read the arguments

```python
if len(sys.argv) != 3:
    print('Usage: ros2 run ras_services sum_client A B')
    return
```

`sys.argv` is the list of words typed after the program name: for `sum_client 23 40` it is `['…/sum_client', '23', '40']`. They are **text**, so we convert them with `int(...)` later.

### Step 3 — Create the node and the client

```python
rclpy.init()
node = rclpy.create_node('add_two_ints_client')
client = node.create_client(AddTwoInts, 'add_two_ints')
```

Same type and same name as the server.

### Step 4 — Wait for the server

```python
if not client.wait_for_service(timeout_sec=5.0):
    node.get_logger().error('Service /add_two_ints not available. Is sum_server running?')
    ...
```

If the server is not running, the client waits up to 5 s and then gives a clear error instead of hanging forever.

### Step 5 — Fill the request

```python
request = AddTwoInts.Request()
request.a = int(sys.argv[1])
request.b = int(sys.argv[2])
```

### Step 6 — Send it and wait for the response

```python
future = client.call_async(request)
rclpy.spin_until_future_complete(node, future)
response = future.result()
```

- `call_async` sends the request and immediately returns a **future**: a "ticket" for an answer that has not arrived yet.
- `spin_until_future_complete` keeps ROS 2 working **until the answer arrives**.
- `future.result()` is the response: `response.sum`.

> ⚠️ Do not use `client.call(request)` (the blocking version) in these simple nodes: with nobody spinning the node it waits forever.

---

## 2. Full code — `sum_client.py`

<!-- code: ras_services/ras_services/sum_client.py -->
```python
import sys

import rclpy
from example_interfaces.srv import AddTwoInts


def main():
    # 1. Read the two numbers from the command line: ros2 run ras_services sum_client 2 3
    if len(sys.argv) != 3:
        print('Usage: ros2 run ras_services sum_client A B')
        return

    rclpy.init()
    node = rclpy.create_node('add_two_ints_client')
    client = node.create_client(AddTwoInts, 'add_two_ints')       # 2. Create the client

    # 3. Wait until the server exists
    if not client.wait_for_service(timeout_sec=5.0):
        node.get_logger().error('Service /add_two_ints not available. Is sum_server running?')
        node.destroy_node()
        rclpy.try_shutdown()
        return

    # 4. Fill the request
    request = AddTwoInts.Request()
    request.a = int(sys.argv[1])
    request.b = int(sys.argv[2])

    # 5. Send it and wait for the response
    future = client.call_async(request)
    rclpy.spin_until_future_complete(node, future)

    response = future.result()
    if response is not None:
        node.get_logger().info(f'Result: {request.a} + {request.b} = {response.sum}')
    else:
        node.get_logger().error('Service call failed')

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

> 💡 The client has **no callback and no `spin`**: it sends one request, prints the answer and ends. That is normal for a client that does a single call.

Next: register both executables, build and run.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Service Server](service_server) | [4 · Services](service_index) | [Register, Build & Run](service_integration) |
