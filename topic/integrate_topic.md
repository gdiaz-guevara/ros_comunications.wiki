🏠 [Home](Home) › [3 · Topics](ROS-Topics) › **Register, Build & Run**

# 3 · Register, Build and Run

Writing the `.py` files is not enough: `ros2 run` only knows the executables listed in **`setup.py`**.

## 1. Check the files

```text
ras_ws/src/ras_topics/
├── package.xml
├── setup.py               ← we edit this
└── ras_topics/
    ├── __init__.py
    ├── publisher.py
    ├── subscriber.py
    ├── turtle_driver.py
    └── pose_listener.py
```

## 2. Register the executables in `setup.py`

Open `~/ras_ws/src/ras_topics/setup.py` and fill the `console_scripts` list at the end:

```python
    entry_points={
        'console_scripts': [
            # executable name = package.python_file:function
            'publisher = ras_topics.publisher:main',
            'subscriber = ras_topics.subscriber:main',
            'turtle_driver = ras_topics.turtle_driver:main',
            'pose_listener = ras_topics.pose_listener:main',
        ],
    },
```

Read `'publisher = ras_topics.publisher:main'` as: *the executable `publisher` runs the function `main` of the file `ras_topics/publisher.py`*.

> ⚠️ Each line ends with a **comma**. Forgetting one gives `SyntaxError` or makes two executables disappear.

## 3. Build and source

```bash
cd ~/ras_ws
colcon build --packages-select ras_topics
source install/setup.bash
```

✅ **Checkpoint**

```bash
ros2 pkg executables ras_topics
```

```text
ras_topics pose_listener
ras_topics publisher
ras_topics subscriber
ras_topics turtle_driver
```

## 4. Run the publisher and the subscriber

**Terminal 1:**

```bash
ros2 run ras_topics publisher
```

```text
[INFO] [1763600000.123] [simple_publisher]: Published: "Hello ROS 2! Count: 0"
[INFO] [1763600000.623] [simple_publisher]: Published: "Hello ROS 2! Count: 1"
```

**Terminal 2:**

```bash
ros2 run ras_topics subscriber
```

```text
[INFO] [1763600001.124] [simple_subscriber]: I heard: "Hello ROS 2! Count: 2"
[INFO] [1763600001.624] [simple_subscriber]: I heard: "Hello ROS 2! Count: 3"
```

✅ The subscriber prints what the publisher sends. It starts at whatever count is current: messages sent before it started are not received.

**Terminal 3** — inspect it:

```bash
ros2 topic info /chatter            # Publisher count: 1, Subscription count: 1
ros2 topic echo /chatter            # another subscriber, from the terminal
ros2 topic hz /chatter              # ≈ 2 Hz
```

Start **a second subscriber** with another node name, then open `rqt_graph`:

```bash
ros2 run ras_topics subscriber --ros-args -r __node:=second_subscriber
rqt_graph
```

![rqt_graph: one publisher, two subscribers on /chatter](images/topics/rqt_chatter.png)

One publisher, two subscribers: that is the **many‑to‑many** property of topics. (`-r __node:=...` renames the node; two nodes with the same name are confusing.)

## 5. Run the turtle examples

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node
# Terminal 2
ros2 run ras_topics turtle_driver
# Terminal 3
ros2 run ras_topics pose_listener
```

```text
[INFO] [...] [pose_listener]: x = 7.49  y = 7.95  theta = 1.76 rad
[INFO] [...] [pose_listener]: x = 6.95  y = 8.95  theta = 2.34 rad
```

The turtle draws a circle and the listener prints its position once per second. In `rqt_graph`:

![rqt_graph: turtle_driver → /turtle1/cmd_vel → turtlesim → /turtle1/pose → pose_listener](images/topics/rqt_turtle.png)

Stop every node with **Ctrl+C**.

## 6. Common problems

| Problem | Cause → fix |
|---------|-------------|
| `Package 'ras_topics' not found` | You did not source: `source ~/ras_ws/install/setup.bash` |
| `No executable found` | The executable is not in `setup.py`, or you did not rebuild and source after adding it |
| The subscriber prints nothing | Different topic names or message types. Compare with `ros2 topic info /chatter` |
| `ModuleNotFoundError: No module named 'ras_topics.publisher'` | The `.py` file is in the wrong folder: it must be in `ras_topics/ras_topics/` |
| You edited the `.py` but nothing changed | Rebuild (`colcon build`), or build once with `--symlink-install` so edits are used directly |

> 💡 From now on, build with `colcon build --symlink-install`: after editing a Python file you only need to run it again. You still need to rebuild when you **add** a new file to `setup.py`.

Next: 📝 [Topics activity](activity_topic).

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Subscriber](subscriber) | [3 · Topics](ROS-Topics) | [📝 Topics Activity](activity_topic) |
