🏠 [Home](Home) › [2 · Workspace & Packages](workspace) › **Creating a Package**

# 2 · Creating a Package

A **package** is a folder that groups related code: nodes, launch files, configuration. It is the unit that `colcon` builds and that `ros2 run` looks for.

---

## 1. The command

```bash
ros2 pkg create <package_name> --build-type <type> --dependencies <deps...>
```

| Option | Meaning |
|--------|---------|
| `--build-type ament_python` | Package written in **Python** (the one we use) |
| `--build-type ament_cmake` | Package written in C++ — or a package of **interfaces** ([module 6](custom)) |
| `--dependencies rclpy std_msgs` | Other packages yours needs. They are written in `package.xml` for you |

---

## 2. Create `ras_topics`

This is the package you will use in modules 3 to 8:

```bash
cd ~/ras_ws/src
ros2 pkg create ras_topics --build-type ament_python --license Apache-2.0 \
  --dependencies rclpy std_msgs geometry_msgs turtlesim
```

| Dependency | Why |
|------------|-----|
| `rclpy` | The ROS 2 library for Python: nodes, publishers, subscribers… |
| `std_msgs` | Simple messages: `String`, `Int32`, `Float32`, `Bool`… |
| `geometry_msgs` | Geometry messages: `Twist` (velocities), `Vector3`, `Pose`… |
| `turtlesim` | The messages of the turtle (`turtlesim/msg/Pose`) |

---

## 3. What was created

```text
ras_ws/src/ras_topics/
├── package.xml          # name, description, license and DEPENDENCIES
├── setup.py             # how to install the package — and the list of EXECUTABLES
├── setup.cfg            # where the executables go (do not touch)
├── LICENSE              # the license text (because of --license)
├── resource/
│   └── ras_topics       # empty "marker" file: lets ROS 2 find the package (do not delete)
├── ras_topics/          # ⭐ YOUR PYTHON FILES GO HERE (same name as the package)
│   └── __init__.py      # empty, required: makes the folder a Python module
└── test/                # automatic style tests (optional)
```

> ⚠️ There are **two** folders called `ras_topics`: the package (`src/ras_topics/`) and, inside it, the Python module (`src/ras_topics/ras_topics/`). Your nodes go in the **inner** one.

### `package.xml` — dependencies

```xml
  <depend>rclpy</depend>
  <depend>std_msgs</depend>
  <depend>geometry_msgs</depend>
  <depend>turtlesim</depend>
```

If later you `import` something from another package (for example your custom messages in [module 6](custom)), add a `<depend>` line here.

### `setup.py` — executables

At the end of `setup.py` there is an empty list called `console_scripts`. Every node you want to run with `ros2 run` must be registered there with this form:

```python
    entry_points={
        'console_scripts': [
            # 'executable_name = package_name.file_name:function',
            'publisher = ras_topics.publisher:main',
        ],
    },
```

You will fill it in [module 3](integrate_topic).

---

## 4. Build the (empty) package

```bash
cd ~/ras_ws
colcon build --packages-select ras_topics
source install/setup.bash
```

✅ **Checkpoint**

```bash
ros2 pkg list | grep ras_topics      # → ras_topics
```

---

## 5. C++ packages (for reference)

```bash
ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp std_msgs
```

It creates `CMakeLists.txt`, `package.xml`, `include/` and `src/`. In this course we only use `ament_cmake` for the interface package of [module 6](custom).

Next: **[Topics](ROS-Topics)**.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Workspace](workspace) | [2 · Workspace & Packages](workspace) | [Topics Overview](ROS-Topics) |
