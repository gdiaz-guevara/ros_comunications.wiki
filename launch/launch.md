🏠 [Home](Home) › **8 · Launch Files**

# 8 · Launch Files

## 1. Why launch files?

A real robot runs **many nodes**, each with its own parameters. Opening 10 terminals and typing 10 `ros2 run` commands with all their `-p` options is slow and error‑prone.

A **launch file** is a Python file that describes **which nodes to start and how** (name, namespace, parameters). One command starts everything:

```bash
ros2 launch <package> <file>.launch.py
```

```mermaid
flowchart LR
    L["robots.launch.py"] --> N1["robot_status_params<br/>name: baxter · namespace: robot1<br/>params: dict in the launch file"]
    L --> N2["robot_status_params<br/>name: pepper · namespace: robot2<br/>params: config/robots.yaml"]
    L --> N3["robot_status_subscriber<br/>namespace: robot1"]
    N1 -- "/robot1/robot_status" --> N3
```

---

## 2. Prepare the package

### 2.1 Folders

```bash
cd ~/ras_ws/src/ras_topics
mkdir launch config
```

```text
ras_ws/src/ras_topics/
├── config/
│   └── robots.yaml               ← parameters file
├── launch/
│   ├── talker_listener.launch.py ← first example
│   └── robots.launch.py          ← second example
├── package.xml
├── setup.py
└── ras_topics/ …
```

### 2.2 Install the launch and config files — `setup.py`

`colcon` only installs what `setup.py` tells it. Add two imports at the top and two lines to `data_files`:

<!-- code: ras_topics/setup.py -->
```python
import os
from glob import glob

from setuptools import find_packages, setup

package_name = 'ras_topics'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        # install the launch files and the YAML files
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py')),
        (os.path.join('share', package_name, 'config'), glob('config/*.yaml')),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='gabriel',
    maintainer_email='gabrieldiaz85@hotmail.com',
    description='Topics, timers, custom messages, parameters and launch files',
    license='Apache-2.0',
    entry_points={
        'console_scripts': [
            # executable name = package.python_file:function
            'publisher = ras_topics.publisher:main',
            'subscriber = ras_topics.subscriber:main',
            'turtle_driver = ras_topics.turtle_driver:main',
            'pose_listener = ras_topics.pose_listener:main',
            'timer_publisher = ras_topics.timer_publisher:main',
            'robot_status_publisher = ras_topics.robot_status_publisher:main',
            'robot_status_subscriber = ras_topics.robot_status_subscriber:main',
            'robot_status_params = ras_topics.robot_status_params:main',
        ],
    },
)
```

| Line | Means |
|------|-------|
| `glob('launch/*.launch.py')` | Every file of `launch/` ending in `.launch.py` |
| `os.path.join('share', package_name, 'launch')` | …is copied to `install/ras_topics/share/ras_topics/launch/`, where `ros2 launch` looks for it |

> 💡 This is the complete `setup.py` of the course package, with all the executables of modules 3 to 8.

### 2.3 Dependencies — `package.xml`

```xml
  <exec_depend>launch</exec_depend>
  <exec_depend>launch_ros</exec_depend>
```

---

## 3. First launch file: publisher + subscriber

`launch/talker_listener.launch.py`:

<!-- code: ras_topics/launch/talker_listener.launch.py -->
```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    return LaunchDescription([
        Node(package='ras_topics', executable='publisher', output='screen'),
        Node(package='ras_topics', executable='subscriber', output='screen'),
    ])
```

- `generate_launch_description()` is the function `ros2 launch` looks for. Its name is fixed.
- Each `Node(...)` is the equivalent of one `ros2 run`.
- `output='screen'` shows the node's messages in the terminal.

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select ras_topics
source install/setup.bash
ros2 launch ras_topics talker_listener.launch.py
```

```text
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [publisher-1]: process started with pid [27714]
[INFO] [subscriber-2]: process started with pid [27715]
[publisher-1] [INFO] [...] [simple_publisher]: Published: "Hello ROS 2! Count: 0"
[subscriber-2] [INFO] [...] [simple_subscriber]: I heard: "Hello ROS 2! Count: 0"
```

Two nodes, one command. Each line starts with the process that printed it.

---

## 4. Second launch file: two robots with different parameters

The same executable can run **several times** with different settings. To avoid conflicts, each copy gets its own **node name** (`name=`) and **namespace** (`namespace=`), which is a prefix added to its topics: `robot_status` becomes `/robot1/robot_status`.

`config/robots.yaml`:

<!-- code: ras_topics/config/robots.yaml -->
```yaml
# Parameters for the node called "pepper" in the namespace "robot2"
/robot2/pepper:
  ros__parameters:
    robot_name: "pepper"
    battery_level: 35.5
    is_active: false
    period: 2.0
```

> ⚠️ In the YAML file the node is written with its **full name**: `/<namespace>/<name>`.

`launch/robots.launch.py`:

<!-- code: ras_topics/launch/robots.launch.py -->
```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    # Full path of config/robots.yaml once the package is installed
    params_file = os.path.join(
        get_package_share_directory('ras_topics'), 'config', 'robots.yaml')

    return LaunchDescription([
        # Robot 1: parameters written directly in the launch file
        Node(
            package='ras_topics',
            executable='robot_status_params',
            name='baxter',                   # renames the node
            namespace='robot1',              # topic becomes /robot1/robot_status
            output='screen',
            parameters=[{'robot_name': 'baxter', 'battery_level': 80.0}],
        ),
        # Robot 2: same program, parameters read from a YAML file
        Node(
            package='ras_topics',
            executable='robot_status_params',
            name='pepper',
            namespace='robot2',
            output='screen',
            parameters=[params_file],
        ),
        # A subscriber listening to robot 1
        Node(
            package='ras_topics',
            executable='robot_status_subscriber',
            namespace='robot1',
            output='screen',
        ),
    ])
```

```bash
colcon build --symlink-install --packages-select ras_topics     # new files → rebuild
ros2 launch ras_topics robots.launch.py
```

```text
[robot_status_params-1] [INFO] [...] [robot1.baxter]: baxter: battery 80.0 %, active = True
[robot_status_params-2] [INFO] [...] [robot2.pepper]: pepper: battery 35.5 %, active = False
[robot_status_subscriber-3] [INFO] [...] [robot1.robot_status_subscriber]: baxter: battery 80.0 %, ACTIVE
```

✅ **Checkpoint** — in another terminal:

```bash
ros2 node list
# /robot1/baxter  /robot1/robot_status_subscriber  /robot2/pepper
ros2 topic list | grep robot_status
# /robot1/robot_status  /robot2/robot_status
ros2 param get /robot2/pepper battery_level
# Double value is: 35.5
```

| Option of `Node(...)` | What it does |
|-----------------------|--------------|
| `package`, `executable` | What to run (like `ros2 run <package> <executable>`) |
| `name` | Renames the node (like `-r __node:=...`) |
| `namespace` | Prefix for the node and its topics |
| `parameters=[{...}]` | Parameters as a Python dictionary |
| `parameters=[file]` | Parameters from a YAML file (full path) |
| `remappings=[('old', 'new')]` | Renames a topic, e.g. `[('robot_status', 'status')]` |
| `output='screen'` | Print the node's logs in the terminal |

---

## 5. Stopping a launch

Press **Ctrl+C** once and wait. Launch sends Ctrl+C to every node.

> 💡 It is **normal** that some Python nodes print a `KeyboardInterrupt` traceback and `process has died ... exit code -2` when you stop a launch with Ctrl+C: they receive the signal twice (from the terminal and from launch). The official ROS 2 demo nodes do the same. It is not an error in your code.

---

## 6. Common problems

| Problem | Cause → fix |
|---------|-------------|
| `file 'xxx.launch.py' was not found in the share directory` | The `data_files` lines are missing in `setup.py`, or you did not rebuild after creating the file |
| `executable 'xxx' not found` | Wrong `executable=` (it is the name in `console_scripts`, not the `.py` file name) |
| The YAML parameters are ignored | The node name in the YAML does not match `/<namespace>/<name>`, or the path is wrong |
| Two nodes with the same name | Give each copy a different `name=` or `namespace=` |

Next: 📝 [Integration activity](activity_custom) — combine everything you learned.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Parameters](parameter) | [8 · Launch Files](launch) | [📝 Integration Activity](activity_custom) |
