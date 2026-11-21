🏠 [Home](Home) › [9 · Arduino & ESP32](platformio_intro) › **ROS 2 → Arduino**

# 9 · ROS 2 → Arduino (Serial)

**Goal:** publish `"1"` or `"0"` on a ROS 2 topic and turn the Arduino LED on or off.

```mermaid
flowchart LR
    T["ros2 topic pub<br/>/transmitter 'data: 1'"] --> N["transmitter node<br/>(Python, pyserial)"]
    N -- "USB · /dev/ttyACM0 · 115200 baud<br/>bytes b'1'" --> A["Arduino<br/>serial_led firmware"]
    A --> L["💡 LED ON"]
```

---

## 1. Serial communication in 5 ideas

| Idea | Meaning |
|------|---------|
| **Serial** | Data travels **one bit after another** through a wire. Over USB the Arduino appears in Linux as a file: `/dev/ttyACM0` |
| **TX / RX** | TX transmits, RX receives. One device's TX goes to the other's RX (the USB cable does it for you) |
| **Baud rate** | Speed in bits per second. **Both sides must use the same value** — here `115200`. Different speeds = garbage |
| **Buffer** | Received bytes wait in a small memory (a mailbox) until the program reads them. `Serial.available()` says how many are waiting |
| **Text** | Data arrives as **characters**: the text `"1"` is not the number `1`. `.toInt()` converts it |

---

## 2. The firmware

Create a PlatformIO project `serial_led` (Arduino Uno). **`platformio.ini`:**

<!-- code: ras_firmware/serial_led/platformio.ini -->
```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
monitor_speed = 115200
monitor_filters = send_on_enter
```

**`src/main.cpp`:**

<!-- code: ras_firmware/serial_led/src/main.cpp -->
```cpp
// ROS 2 -> Arduino: "1" turns the on-board LED on, anything else turns it off.
// Use it with: ros2 run arduinobot_firmware transmitter
#include <Arduino.h>

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);    // LED pin as output
    Serial.begin(115200);            // open serial port at 115200 baud
    Serial.setTimeout(1);            // wait max 1 ms when reading
}

void loop() {
    if (Serial.available()) {                    // any data waiting?
        int x = Serial.readString().toInt();     // read text, convert to number
        if (x == 1) {
            Serial.println("on");                // reply (visible in the Serial Monitor)
            digitalWrite(LED_BUILTIN, HIGH);     // LED on
        } else {
            Serial.println("off");
            digitalWrite(LED_BUILTIN, LOW);      // LED off
        }
    }
    delay(100);                                  // small pause
}
```

| Line | Meaning |
|------|---------|
| `Serial.begin(115200)` | Open the serial port at 115200 baud |
| `Serial.setTimeout(1)` | `readString()` waits at most 1 ms for more characters → fast reaction |
| `if (Serial.available())` | Only read when something arrived (0 = false, any other number = true) |
| `Serial.readString().toInt()` | Read all the waiting text and convert it: `"1"` → `1`, `"hello"` → `0` |
| `x == 1` | **Compare** (two `=`). One `=` would **assign** — a classic bug |
| `Serial.println("on")` | Answer with text + new line |

### Test it without ROS: the serial monitor

**Upload**, then open the **Monitor** (🔌). Type a value and press **Enter**:

| You type | Arduino answers | LED |
|----------|-----------------|-----|
| `1` | `on` | ON |
| `0` | `off` | OFF |
| `7` | `off` | OFF |
| `hello` | `off` | OFF |

> ⚠️ **Close the serial monitor** (click on the terminal and press `Ctrl+C`, or the 🗑 icon of the terminal) **before** running the ROS 2 node: only **one program** can use the port at a time.

---

## 3. The ROS 2 package `arduinobot_firmware`

This package holds the Python nodes that talk to the boards (this page and the next ones).

```bash
cd ~/ras_ws/src
ros2 pkg create arduinobot_firmware --build-type ament_python --license Apache-2.0 \
  --dependencies rclpy std_msgs
sudo apt install -y python3-serial      # pyserial (already installed if you followed Setup)
```

Add pyserial to `arduinobot_firmware/package.xml`:

```xml
  <exec_depend>python3-serial</exec_depend>
```

### The new piece: `pyserial`

`pyserial` is the Python twin of the Arduino `Serial` object:

| Python (`import serial`) | What it does | Arduino side |
|--------------------------|--------------|--------------|
| `serial.Serial('/dev/ttyACM0', 115200, timeout=0.1)` | Open the port (like dialing a phone number) | `Serial.begin(115200)` |
| `arduino.write(b'1')` | Send bytes | `Serial.readString()` |
| `arduino.readline()` | Read one line (next page) | `Serial.println()` |

Wires carry **bytes**, not Python strings, so we convert: `'1'.encode('utf-8')` → `b'1'`.

### Parameters: port and speed

The port changes between computers (`/dev/ttyACM0`, `/dev/ttyACM1`, `/dev/ttyUSB0`…). Instead of editing the code, they are **parameters** ([module 7](parameter)):

| Parameter | Default | Must match |
|-----------|---------|------------|
| `host` | `/dev/ttyACM0` | The port of your board (`ls /dev/tty*`) |
| `baud_rate` | `115200` | `Serial.begin(115200)` in the firmware |

---

## 4. The node — `transmitter.py`

Create `arduinobot_firmware/arduinobot_firmware/transmitter.py`:

<!-- code: arduinobot_firmware/arduinobot_firmware/transmitter.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from std_msgs.msg import String
import serial                  # pyserial: talk to the serial (USB) port

node = None
arduino = None


def msg_callback(msg):
    # Every message on /transmitter is sent to the Arduino
    global node, arduino
    node.get_logger().info(f'Sending to Arduino: {msg.data}')
    arduino.write(msg.data.encode('utf-8'))          # text -> bytes -> USB cable


def set_arduino_conf():
    global node
    host = node.get_parameter('host').value           # e.g. /dev/ttyACM0
    baud_rate = node.get_parameter('baud_rate').value  # must match Serial.begin() in the firmware
    return serial.Serial(host, baud_rate, timeout=0.1)


def main():
    global node, arduino
    rclpy.init()
    node = rclpy.create_node('serial_transmitter')
    node.declare_parameter('host', '/dev/ttyACM0')     # default port
    node.declare_parameter('baud_rate', 115200)        # default speed
    arduino = set_arduino_conf()
    node.create_subscription(String, 'transmitter', msg_callback, 10)

    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    arduino.close()
    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

```mermaid
flowchart TB
    A["main(): rclpy.init + create_node('serial_transmitter')"] --> B["declare host, baud_rate"]
    B --> C["set_arduino_conf(): serial.Serial(host, baud_rate) — open the port"]
    C --> D["create_subscription(String, 'transmitter', msg_callback)"]
    D --> E["rclpy.spin(node) — wait"]
    E -- "message on /transmitter" --> F["msg_callback(): arduino.write(msg.data.encode())"]
    F --> E
```

`node` and `arduino` are **global** so that `msg_callback()` uses the same node and the same open port that `main()` created.

### Register it — `setup.py`

```python
    entry_points={
        'console_scripts': [
            'transmitter = arduinobot_firmware.transmitter:main',
        ],
    },
```

---

## 5. Build, run and test

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select arduinobot_firmware
source install/setup.bash
ros2 run arduinobot_firmware transmitter --ros-args -p host:=/dev/ttyACM0
```

In another terminal:

```bash
ros2 topic pub --once /transmitter std_msgs/msg/String "data: '1'"     # LED ON
ros2 topic pub --once /transmitter std_msgs/msg/String "data: '0'"     # LED OFF
```

```text
[INFO] [...] [serial_transmitter]: Sending to Arduino: 1
[INFO] [...] [serial_transmitter]: Sending to Arduino: 0
```

✅ The LED follows your commands.

> 💡 When the port opens, the Uno **resets** (about 2 s). A command sent in that moment is lost: wait a couple of seconds after starting the node.

---

## 6. When the port does not open

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `could not open port /dev/ttyACM0: No such file or directory` | Wrong port name | `ls /dev/tty*` before and after plugging the board; use `-p host:=...` |
| `Permission denied: '/dev/ttyACM0'` | Your user cannot use serial ports | `sudo usermod -a -G dialout $USER`, then log out and in |
| `Device or resource busy` | Another program uses the port | Close the PlatformIO serial monitor or the other node |
| The node runs but the LED does not react | Baud rate mismatch | `115200` in `Serial.begin()` **and** in `baud_rate` |
| Upload fails with `ser_open(): can't open device` | The ROS node is using the port | Stop the node (Ctrl+C) before uploading firmware |

## 7. Try it

| Challenge | Hint |
|-----------|------|
| Use `2` as ON | Change `x == 1` and re‑upload |
| Friendlier answer | Change `"on"` to `"LED is ON"` |
| Blink on command | When `x == 2`, blink 3 times with `delay()` |

Next: the other direction — **[Arduino → ROS 2](serial_arduino_to_ros)**.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Arduino Basics](arduino_basics) | [9 · Arduino & ESP32](platformio_intro) | [Arduino → ROS 2](serial_arduino_to_ros) |
