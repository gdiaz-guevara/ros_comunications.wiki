🏠 [Home](Home) › **5 · Timers**

# 5 · Timers

## 1. The problem with `while` + `sleep`

The publisher of [module 3](publisher) used a loop:

```python
while rclpy.ok():
    pub.publish(msg)
    time.sleep(0.5)
```

It works, but while the program sleeps **it cannot do anything else**: it cannot receive messages, answer services or run another periodic task. Real nodes do several things at the same time.

## 2. What is a timer?

A **timer** calls a function (a callback) **periodically**. You say *"run `timer_callback` every 0.5 s"* and `rclpy.spin()` takes care of the rest — and while it waits, the same node can also receive messages or answer services.

```mermaid
sequenceDiagram
    participant S as rclpy.spin(node)
    participant T as timer_callback()
    S->>T: t = 0.5 s
    T-->>S: publish, return
    Note over S: free: other callbacks<br/>(subscribers, services) can run
    S->>T: t = 1.0 s
    T-->>S: publish, return
```

```python
node.create_timer(0.5, timer_callback)    # period in SECONDS, function to call
```

| Period | Frequency |
|--------|-----------|
| `1.0` | 1 Hz (once per second) |
| `0.5` | 2 Hz |
| `0.1` | 10 Hz |
| `1.0 / 30` | 30 Hz |

> ⚠️ The callback must be **short**. Do not use `time.sleep()` inside it: while it sleeps, nothing else of the node runs.

---

## 3. A publisher with a timer

The same text publisher, rewritten with a timer. Create `ras_topics/ras_topics/timer_publisher.py`:

<!-- code: ras_topics/ras_topics/timer_publisher.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from std_msgs.msg import String

# Global variables: created in main(), used inside the timer callback
node = None
pub = None
count = 0


def timer_callback():
    # Runs automatically every 0.5 s
    global node, pub, count
    msg = String()
    msg.data = f'Hello from a timer! Count: {count}'
    pub.publish(msg)
    node.get_logger().info(f'Published: "{msg.data}"')
    count += 1


def main():
    global node, pub
    rclpy.init()
    node = rclpy.create_node('timer_publisher')
    pub = node.create_publisher(String, 'chatter', 10)
    node.create_timer(0.5, timer_callback)    # period in seconds, function to call

    try:
        rclpy.spin(node)                      # spin is what makes the timer run
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

What changed compared with `publisher.py`:

| `publisher.py` (loop) | `timer_publisher.py` (timer) |
|-----------------------|------------------------------|
| The work is inside `while rclpy.ok():` | The work is inside `timer_callback()` |
| `time.sleep(0.5)` sets the rhythm | `create_timer(0.5, …)` sets the rhythm |
| `node`, `pub`, `count` are local variables of `main()` | They are **global**: `main()` creates them, the callback uses them |
| No `spin` | `rclpy.spin(node)` — without it the timer never fires |

> 💡 `count` is global **and the callback changes it** (`count += 1`). Without `global count` inside the callback, Python would think `count` is a new local variable and fail with `UnboundLocalError`.

---

## 4. Register, build and run

Add to `console_scripts` in `ras_topics/setup.py`:

```python
            'timer_publisher = ras_topics.timer_publisher:main',
```

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select ras_topics
source install/setup.bash
ros2 run ras_topics timer_publisher
```

```text
[INFO] [...] [timer_publisher]: Published: "Hello from a timer! Count: 0"
[INFO] [...] [timer_publisher]: Published: "Hello from a timer! Count: 1"
```

✅ **Checkpoint** — in another terminal:

```bash
ros2 topic hz /chatter
```

```text
average rate: 2.000
```

Your `subscriber` from module 3 also works with it, because the topic and the type are the same: `ros2 run ras_topics subscriber`.

---

## 5. Try it

1. Change the period to `0.1` and check with `ros2 topic hz /chatter` (≈ 10 Hz).
2. Add a **second timer** with period `2.0` whose callback logs `"Still alive"`. Both timers run in the same node, each at its own rhythm.
3. Put `time.sleep(1.0)` inside `timer_callback` and look at `ros2 topic hz`: what happens to the frequency? (Then remove it!)

Next: create your own message type in [Custom Interfaces](custom) — the example uses a timer.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 Services Activity](service_activity) | [5 · Timers](timer) | [Custom Interfaces](custom) |
