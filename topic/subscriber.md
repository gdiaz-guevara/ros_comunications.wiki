🏠 [Home](Home) › [3 · Topics](ROS-Topics) › **Subscriber**

# 3 · Writing a Subscriber

A **subscriber** receives the messages of a topic. The key idea is the **callback**:

> A **callback** is a function that **you** write but **ROS 2 calls** — automatically, every time a message arrives. You never call it yourself.

```mermaid
sequenceDiagram
    participant P as publisher
    participant R as ROS 2
    participant S as subscriber (spin)
    P->>R: publish("Hello… 0")
    R->>S: chatter_callback(msg)
    P->>R: publish("Hello… 1")
    R->>S: chatter_callback(msg)
```

## Where the file goes

```text
ras_ws/src/ras_topics/ras_topics/
├── __init__.py
├── publisher.py
└── subscriber.py     ← create this file
```

---

## 1. A text subscriber, step by step

### Step 1 — Imports

```python
import rclpy
from std_msgs.msg import String
```

The type **must be the same** as the publisher's (`String`).

### Step 2 — A global variable for the node

```python
node = None
```

The callback needs the node (to print with its logger), but the node is created inside `main()`. A **global variable** solves it: `main()` stores the node there, and the callback reads it.

### Step 3 — The callback

```python
def chatter_callback(msg):
    global node
    node.get_logger().info(f'I heard: "{msg.data}"')
```

`msg` is the message that arrived; its field is `msg.data`, exactly like in the publisher.

### Step 4 — Create the subscriber

```python
node.create_subscription(String, 'chatter', chatter_callback, 10)
```

| Argument | Meaning |
|----------|---------|
| `String` | Message type |
| `'chatter'` | Topic name — the **same** as the publisher |
| `chatter_callback` | The function to call for each message (**without** parentheses: we give the function, we do not call it) |
| `10` | Queue size |

### Step 5 — Spin

```python
rclpy.spin(node)
```

`spin` keeps the program alive **waiting for messages** and calls the callback for each one. Without `spin`, `main()` would end immediately and nothing would be received.

### Full code — `subscriber.py`

<!-- code: ras_topics/ras_topics/subscriber.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from std_msgs.msg import String

node = None    # global variable: the callback needs the node to print with its logger


def chatter_callback(msg):
    # Runs automatically every time a message arrives on /chatter
    global node
    node.get_logger().info(f'I heard: "{msg.data}"')


def main():
    global node
    rclpy.init()                                                       # 1. Start ROS 2
    node = rclpy.create_node('simple_subscriber')                      # 2. Create the node
    node.create_subscription(String, 'chatter', chatter_callback, 10)  # 3. Create the subscriber

    try:
        rclpy.spin(node)                                               # 4. Wait for messages
    except (KeyboardInterrupt, ExternalShutdownException):             # Ctrl+C stops spin
        pass

    node.destroy_node()                                                # 5. Clean up
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

---

## 2. Listening to the turtle

turtlesim publishes its position on `/turtle1/pose` with the type `turtlesim/msg/Pose`:

```bash
ros2 interface show turtlesim/msg/Pose
```

```text
float32 x
float32 y
float32 theta
float32 linear_velocity
float32 angular_velocity
```

Create `ras_topics/ras_topics/pose_listener.py`:

<!-- code: ras_topics/ras_topics/pose_listener.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from turtlesim.msg import Pose

node = None


def pose_callback(msg):
    global node
    # turtlesim publishes ~60 poses per second: print at most one per second
    node.get_logger().info(
        f'x = {msg.x:.2f}  y = {msg.y:.2f}  theta = {msg.theta:.2f} rad',
        throttle_duration_sec=1.0)


def main():
    global node
    rclpy.init()
    node = rclpy.create_node('pose_listener')
    node.create_subscription(Pose, '/turtle1/pose', pose_callback, 10)

    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

> 💡 turtlesim publishes about **60 poses per second**. `throttle_duration_sec=1.0` prints at most one line per second so the terminal stays readable. The callback still runs 60 times per second.

> 💡 `{msg.x:.2f}` prints the number with 2 decimals.

Next: register both files in `setup.py`, build and run them.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Publisher](publisher) | [3 · Topics](ROS-Topics) | [Register, Build & Run](integrate_topic) |
