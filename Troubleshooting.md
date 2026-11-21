🏠 [Home](Home) › **Troubleshooting**

# 🆘 Troubleshooting & FAQ

The most common errors of the course, grouped by topic. Use `Ctrl+F` to search for the message you see.

---

## Terminal and environment

| Message / symptom | Cause | Fix |
|-------------------|-------|-----|
| `ros2: command not found` | ROS 2 not sourced | `source /opt/ros/jazzy/setup.bash`, or add it to `~/.bashrc` ([Setup § 1](Environment-Setup#1-install-ros-2-jazzy)) |
| `Package 'ras_topics' not found` | Your workspace is not sourced, or the package was not built | `cd ~/ras_ws && colcon build && source install/setup.bash` |
| `No executable found` | Not registered in `setup.py`, or not rebuilt/sourced after adding it | Check `console_scripts`, rebuild, open a new terminal |
| You see nodes, turtles or topics you did not start | Someone on the same network uses your `ROS_DOMAIN_ID` | Use your own number ([Setup § 4](Environment-Setup#4-use-your-own-ros_domain_id-important-in-class)) |
| `ros2 topic list` does not show the topics of another terminal | Different `ROS_DOMAIN_ID` in each terminal | `echo $ROS_DOMAIN_ID` in both; they must match |

## Building with colcon

| Message / symptom | Cause | Fix |
|-------------------|-------|-----|
| `build/ install/ log/` appeared inside `src/` | You ran `colcon build` inside `src/` | Delete them; always build from `~/ras_ws` |
| `Duplicate package names not supported` | Two packages with the same name in `src/` (e.g. yours and a copy of the course repo) | Keep only one ([Setup § 3](Environment-Setup#3-create-your-workspace-and-download-the-reference-code)) |
| I edited a `.py` file and nothing changed | Built without `--symlink-install` | `colcon build --symlink-install` once; after that edits are used directly |
| Strange errors after renaming or deleting packages | Old build files | `rm -rf build/ install/ log/ && colcon build` |
| `ModuleNotFoundError: No module named 'ras_custom_interface'` | Interface package not built/sourced, or missing `<depend>` | Build it, source, add `<depend>ras_custom_interface</depend>` ([module 6](custom)) |

## Python nodes

| Message / symptom | Cause | Fix |
|-------------------|-------|-----|
| `ModuleNotFoundError: No module named 'ras_topics.publisher'` | The `.py` file is not in `ras_topics/ras_topics/` | Move it to the inner folder |
| `NameError: name 'node' is not defined` inside a callback | The callback uses a variable created in `main()` | Make it global: `node = None` at the top, `global node` in both functions |
| `UnboundLocalError: cannot access local variable 'count'` | The callback changes a global variable without `global` | Add `global count` in the callback |
| The subscriber receives nothing | Topic name or type differ | `ros2 topic info <topic> -v`: compare type and counts |
| The timer never fires | Missing `rclpy.spin(node)` | Add it at the end of `main()` |
| `ParameterNotDeclaredException` | Using a parameter before declaring it | `node.declare_parameter(...)` first ([module 7](parameter)) |
| `Setting parameter failed: Wrong parameter type` | Integer given to a double parameter (or similar) | Write `20.0` instead of `20` |
| A `KeyboardInterrupt` traceback / `process has died ... exit code -2` when stopping a **launch** with Ctrl+C | The node receives Ctrl+C twice (terminal + launch) | Normal and harmless — the official ROS 2 demos do the same ([module 8 § 5](launch#5-stopping-a-launch)) |

## Services

| Message / symptom | Cause | Fix |
|-------------------|-------|-----|
| Client: `Service /add_two_ints not available` | Server not running or different service name | Start the server; compare names with `ros2 service list` |
| Server logs the request but the client gets nothing | The callback does not `return response` | Add `return response` |
| `Failed to populate field` in `ros2 service call` | Wrong field name, or YAML reads it differently (e.g. `off` = false) | `ros2 interface show <type>`; quote special names: `'off': 0` |

## turtlesim

| Symptom | Fix |
|---------|-----|
| The turtle does not move with `turtle_teleop_key` | Click on the teleop terminal: it needs the keyboard focus |
| The background color did not change after `ros2 param set` | Call `ros2 service call /clear std_srvs/srv/Empty "{}"` |
| `param load` prints `cannot be set because it is read-only` | Normal for `qos_overrides…` and `start_type_description_service` |

## Arduino, ESP32 and PlatformIO

| Message / symptom | Cause | Fix |
|-------------------|-------|-----|
| `could not open port /dev/ttyACM0: No such file or directory` | Wrong port | `ls /dev/tty*` before/after plugging; `-p host:=/dev/ttyACM1` |
| `Permission denied: '/dev/ttyACM0'` | User not in `dialout` | `sudo usermod -a -G dialout $USER`, log out and in |
| `Device or resource busy` / upload fails with `can't open device` | Serial monitor or a ROS node is using the port | Only **one** program per port: close the monitor / stop the node |
| The node runs but the board does not react, or garbage appears | Baud rate mismatch | Same value in `Serial.begin()`, `monitor_speed` and `baud_rate` |
| The first command after starting the node is lost | Opening the port resets the Uno (≈ 2 s) | Wait 2 s after starting the node |
| `/receiver` shows old values with a growing delay | Timer slower than the Arduino | Timer period smaller than the Arduino `delay()` ([module 9](serial_arduino_to_ros#why-a-timer)) |
| PlatformIO: board "Arduino Uno Q" selected | Wrong item in the wizard | Choose **Arduino Uno** under *Atmel AVR* ([module 9](platformio_intro#3-pio-home-and-a-new-project)) |
| `colcon` tries to build the PlatformIO projects | Firmware folder inside the workspace | Create an empty `COLCON_IGNORE` file in that folder |
| ESP32 prints dots forever | Wrong WiFi, 5 GHz, or captive portal network | Phone hotspot at 2.4 GHz; check SSID/password |
| `ConnectionRefusedError` / `TimeoutError` (WiFi nodes) | ESP32 not ready, wrong IP or different network | Wait for `Server started`; use the IP printed in the monitor; `ping` it |
| ESP32 upload: `Failed to connect to ESP32` | Board not in download mode | Hold **BOOT** while uploading |

---

Still stuck? Search the exact error message on [Robotics Stack Exchange](https://robotics.stackexchange.com/questions/tagged/ros2) or in the [ROS 2 Jazzy documentation](https://docs.ros.org/en/jazzy/).
