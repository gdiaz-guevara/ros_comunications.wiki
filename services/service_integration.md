🏠 [Home](Home) › [4 · Services](service_index) › **Register, Build & Run**

# 4 · Register, Build and Run

## 1. Check the files

```text
ras_ws/src/ras_services/
├── package.xml
├── setup.py
├── resource/
│   └── ras_services
└── ras_services/
    ├── __init__.py
    ├── sum_server.py
    └── sum_client.py
```

## 2. `package.xml`

`ros2 pkg create` already wrote the dependencies. Check that these lines exist:

```xml
  <depend>rclpy</depend>
  <depend>example_interfaces</depend>
  <depend>std_srvs</depend>
  <depend>turtlesim</depend>
```

## 3. `setup.py`

Add the two executables to `console_scripts`:

```python
    entry_points={
        'console_scripts': [
            'sum_server = ras_services.sum_server:main',
            'sum_client = ras_services.sum_client:main',
        ],
    },
```

## 4. Build and run

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select ras_services
source install/setup.bash
```

**Terminal 1 — server:**

```bash
ros2 run ras_services sum_server
```

```text
[INFO] [...] [add_two_ints_server]: Service server ready: /add_two_ints
```

**Terminal 2 — client** (source the workspace there too):

```bash
ros2 run ras_services sum_client 23 40
```

```text
[INFO] [...] [add_two_ints_client]: Result: 23 + 40 = 63
```

And terminal 1 shows `Request: 23 + 40 = 63`.

✅ **Checkpoint** — also try:

| Command | Expected |
|---------|----------|
| `ros2 run ras_services sum_client 5` | `Usage: ros2 run ras_services sum_client A B` |
| Stop the server, then `ros2 run ras_services sum_client 1 2` | After 5 s: `Service /add_two_ints not available. Is sum_server running?` |
| `ros2 service list` (server running) | `/add_two_ints` is in the list |
| `ros2 service type /add_two_ints` | `example_interfaces/srv/AddTwoInts` |

## 5. Common problems

| Problem | Cause → fix |
|---------|-------------|
| The client waits 5 s and fails | The server is not running, or the service names differ (`add_two_ints` in both files) |
| `ValueError: invalid literal for int()` | You passed a non‑integer: `sum_client 2.5 3`. `AddTwoInts` uses integers |
| The server shows the request but the client gets nothing | The callback does not `return response` |
| `No executable found` | Missing line in `setup.py`, or you did not rebuild and source |

Next: 📝 [Services activity](service_activity).

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Service Client](service_client) | [4 · Services](service_index) | [📝 Services Activity](service_activity) |
