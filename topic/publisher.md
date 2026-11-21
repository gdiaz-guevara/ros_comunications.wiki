🏠 [Home](Home) › [3 · Topics](ROS-Topics) › **Publisher**

# 3 · Writing a Publisher

A **publisher** is a node that sends messages on a topic. We will write two:

1. `publisher.py` — sends text on `/chatter`.
2. `turtle_driver.py` — sends velocities to turtlesim so the turtle draws a circle.

## Where the file goes

```text
ras_ws/src/ras_topics/
├── package.xml
├── setup.py
└── ras_topics/
    ├── __init__.py
    └── publisher.py      ← create this file
```

```bash
cd ~/ras_ws/src/ras_topics/ras_topics
touch publisher.py
code publisher.py         # or open it with any editor
```

---

## 1. A text publisher, step by step

### Step 1 — Imports

```python
import time

import rclpy                       # the ROS 2 library for Python
from std_msgs.msg import String    # the message type we will send
```

`from std_msgs.msg import String` reads as: *from the package `std_msgs`, folder `msg`, take the type `String`*.

### Step 2 — Start ROS 2 and create the node

```python
rclpy.init()                                   # 1. Start ROS 2
node = rclpy.create_node('simple_publisher')   # 2. Create the node
```

`'simple_publisher'` is the name you will see in `ros2 node list`.

### Step 3 — Create the publisher

```python
pub = node.create_publisher(String, 'chatter', 10)
```

| Argument | Meaning |
|----------|---------|
| `String` | Message type |
| `'chatter'` | Topic name (it becomes `/chatter`) |
| `10` | Queue size ([theory § 3](theory_topics#3-the-queue-size-qos-depth)) |

### Step 4 — Create, fill and publish messages in a loop

```python
while rclpy.ok():                               # while ROS 2 is running
    msg = String()                              # 4. create an empty message
    msg.data = f'Hello ROS 2! Count: {count}'   # 5. fill its field "data"
    pub.publish(msg)                            # 6. publish it
    time.sleep(0.5)                             # 2 messages per second
```

How do you know the field is called `data`? Ask ROS: `ros2 interface show std_msgs/msg/String` → `string data`.

### Step 5 — Stop cleanly

When you press **Ctrl+C**, Python raises an exception. We catch it with `try / except` so the program ends without an ugly error, and then we clean up:

```python
node.destroy_node()        # 7. destroy the node
rclpy.try_shutdown()       #    and stop ROS 2
```

### Full code — `publisher.py`

<!-- code: ras_topics/ras_topics/publisher.py -->
```python
import time

import rclpy
from rclpy.executors import ExternalShutdownException
from std_msgs.msg import String


def main():
    rclpy.init()                                          # 1. Start ROS 2
    node = rclpy.create_node('simple_publisher')          # 2. Create the node
    pub = node.create_publisher(String, 'chatter', 10)    # 3. Create the publisher

    count = 0
    try:
        while rclpy.ok():
            msg = String()                                # 4. Create the message
            msg.data = f'Hello ROS 2! Count: {count}'     # 5. Fill its fields
            pub.publish(msg)                              # 6. Publish it
            node.get_logger().info(f'Published: "{msg.data}"')
            count += 1
            time.sleep(0.5)                               # wait 0.5 s (2 messages per second)
    except (KeyboardInterrupt, ExternalShutdownException):    # Ctrl+C stops the loop
        pass

    node.destroy_node()                                   # 7. Clean up
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

> 💡 `node.get_logger().info(...)` is the ROS 2 version of `print`: it adds the time and the node name, and it also works inside launch files.

> 💡 **`if __name__ == '__main__':`** — lets you also run the file directly with `python3 publisher.py`. `ros2 run` calls `main()` itself.

---

## 2. A publisher that drives the turtle

Same steps, different message: `geometry_msgs/msg/Twist` on `/turtle1/cmd_vel`, the topic turtlesim listens to.

```bash
ros2 interface show geometry_msgs/msg/Twist
```

```text
Vector3  linear      # m/s   → we use linear.x  (forward)
Vector3  angular     # rad/s → we use angular.z (turn left +, right −)
```

Create `ras_topics/ras_topics/turtle_driver.py`:

<!-- code: ras_topics/ras_topics/turtle_driver.py -->
```python
import time

import rclpy
from rclpy.executors import ExternalShutdownException
from geometry_msgs.msg import Twist


def main():
    rclpy.init()
    node = rclpy.create_node('turtle_driver')
    pub = node.create_publisher(Twist, '/turtle1/cmd_vel', 10)

    try:
        while rclpy.ok():
            msg = Twist()
            msg.linear.x = 2.0     # forward speed (m/s)
            msg.angular.z = 1.0    # turning speed (rad/s) -> the turtle draws a circle
            pub.publish(msg)
            time.sleep(0.1)        # 10 commands per second
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

| Change | Effect |
|--------|--------|
| `angular.z = 0.0` | Straight line |
| `angular.z = -1.0` | Circle turning right |
| `linear.x = 4.0` | Bigger circle (radius = linear / angular) |

You will register and run both files in [Register, build and run](integrate_topic). The result:

<p align="center"><img src="images/turtlesim/turtle_circle.png" alt="The turtle drawing a circle" width="300"/></p>

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Topics Theory](theory_topics) | [3 · Topics](ROS-Topics) | [Subscriber](subscriber) |
