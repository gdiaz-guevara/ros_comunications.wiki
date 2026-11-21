🏠 [Home](Home) › [9 · Arduino & ESP32](platformio_intro) › **Arduino → ROS 2**

# 9 · Arduino → ROS 2 (Serial)

**Goal:** the Arduino streams a counter; a ROS 2 node reads it and publishes it on the topic `/receiver`.

```mermaid
flowchart LR
    A["Arduino<br/>serial_counter firmware<br/>Serial.println(x)"] -- "USB · 9600 baud<br/>'0\r\n' '1\r\n' '2\r\n' …" --> N["receiver node<br/>(timer + readline)"]
    N -- "/receiver<br/>std_msgs/msg/String" --> E["ros2 topic echo /receiver"]
```

Same cable, same ideas as the [previous page](serial_ros_to_arduino), but the roles are **reversed**:

| | ROS 2 → Arduino | Arduino → ROS 2 |
|-|-----------------|-----------------|
| Who talks | ROS 2 sends commands | The Arduino streams data |
| Arduino uses | `Serial.available()`, `readString()` | `Serial.println()` |
| ROS 2 uses | `arduino.write()` | `arduino.readline()` |
| ROS 2 node type | Subscriber (waits for messages) | Publisher + **timer** (checks the port) |
| Baud rate | 115200 | 9600 |

---

## 1. The firmware

Create the PlatformIO project `serial_counter` (Arduino Uno). `platformio.ini` as before with `monitor_speed = 9600`. **`src/main.cpp`:**

<!-- code: ras_firmware/serial_counter/src/main.cpp -->
```cpp
// Arduino -> ROS 2: sends a counter 5 times per second.
// Use it with: ros2 run arduinobot_firmware receiver
#include <Arduino.h>

int x = 0;                  // counter that we will stream

void setup() {
    Serial.begin(9600);     // open serial port at 9600 baud
}

void loop() {
    Serial.println(x);      // send x as text + new line
    x++;                    // add 1 to the counter
    delay(200);             // 200 ms between messages
}
```

| | |
|-|-|
| `Serial.println(x)` | Sends the number **as text** plus a line break: `12` travels as the characters `'1' '2' '\r' '\n'` |
| `delay(200)` | 5 messages per second |

**Upload** and open the **Monitor**: you see `0 1 2 3…`. ✅ Then **close the monitor** (only one program can use the port).

---

## 2. Reading lines in Python

### `readline()` — one line at a time

```python
data = arduino.readline()
```

Reads bytes until the line break `\n` (or until the `timeout` of 0.1 s):

| Situation | `readline()` returns |
|-----------|----------------------|
| The Arduino sent `12` + line break | `b'12\r\n'` |
| Nothing arrived within 0.1 s | `b''` (empty) |
| Several lines are waiting | Only the oldest one |

### `decode()` and `strip()` — bytes to clean text

The opposite of `encode()`:

| Step | Value |
|------|-------|
| `data` | `b'12\r\n'` (bytes) |
| `data.decode('utf-8')` | `'12\r\n'` (text with the line break) |
| `.strip()` | `'12'` (clean text) |

> 💡 **Why `try / except`?** When the node connects in the middle of a message, the first bytes can be incomplete and `decode()` fails. We catch the error and skip that reading.

### Why a timer?

Nothing in ROS 2 tells the node "the Arduino sent something", so we **poll** the port with a timer ([module 5](timer)). The timer must be **faster than the Arduino**:

| Arduino sends | Timer reads | Result |
|---------------|-------------|--------|
| 5 lines/s (every 0.2 s) | 1 line/s (`create_timer(1.0, …)`) | Unread lines pile up: `/receiver` shows **old** values with a growing delay ❌ |
| 5 lines/s | 10 lines/s (`create_timer(0.1, …)`) | Always up to date ✅ (when nothing arrived, `readline()` returns `b''` and we skip it) |

---

## 3. The node — `receiver.py`

Create `arduinobot_firmware/arduinobot_firmware/receiver.py`:

<!-- code: arduinobot_firmware/arduinobot_firmware/receiver.py -->
```python
import rclpy
from rclpy.executors import ExternalShutdownException
from std_msgs.msg import String
import serial                  # pyserial

node = None
arduino = None
publisher = None


def timer_callback():
    # Every 0.1 s: read one line from the Arduino and publish it on /receiver
    global node, arduino, publisher
    if not arduino.is_open:
        return
    data = arduino.readline()                     # bytes, e.g. b'12\r\n' (b'' if nothing arrived)
    try:
        decoded = data.decode('utf-8').strip()    # bytes -> clean text: '12'
    except UnicodeDecodeError:
        return                                    # skip a corrupted line
    if decoded == '':
        return                                    # nothing arrived
    msg = String()
    msg.data = decoded
    publisher.publish(msg)
    node.get_logger().info(f'Received from Arduino: {decoded}')


def set_arduino_conf():
    global node
    host = node.get_parameter('host').value
    baud_rate = node.get_parameter('baud_rate').value
    return serial.Serial(host, baud_rate, timeout=0.1)


def main():
    global node, arduino, publisher
    rclpy.init()
    node = rclpy.create_node('serial_receiver')
    node.declare_parameter('host', '/dev/ttyACM0')
    node.declare_parameter('baud_rate', 9600)          # same as Serial.begin(9600)
    arduino = set_arduino_conf()
    publisher = node.create_publisher(String, 'receiver', 10)
    node.create_timer(0.1, timer_callback)    # faster than the Arduino sends (every 0.2 s)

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

Add it to `setup.py`:

```python
    entry_points={
        'console_scripts': [
            'transmitter = arduinobot_firmware.transmitter:main',
            'receiver = arduinobot_firmware.receiver:main',
        ],
    },
```

---

## 4. Build, run and verify

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select arduinobot_firmware
source install/setup.bash
ros2 run arduinobot_firmware receiver --ros-args -p host:=/dev/ttyACM0
```

```text
[INFO] [...] [serial_receiver]: Received from Arduino: 15
[INFO] [...] [serial_receiver]: Received from Arduino: 16
```

In another terminal:

```bash
ros2 topic echo /receiver
ros2 topic hz /receiver          # ≈ 5 Hz, like the Arduino
```

```text
data: '17'
---
data: '18'
---
```

✅ The counter of the Arduino appears as ROS 2 messages.

> 💡 Any firmware that prints **one value per line** works with this node, with no change: for example the distance of the [ultrasonic sensor](hardware_guides#appendix-b--ultrasonic-sensor-hc-sr04).

## 5. Try it

| Challenge | Hint |
|-----------|------|
| Read a potentiometer | Wire it to A0 and send `analogRead(A0)` instead of the counter |
| Publish a number, not text | Publish `std_msgs/msg/Int32` with `msg.data = int(decoded)` (inside the `try`) |
| See the delay problem | Change the timer to `1.0` and watch `/receiver` fall behind the serial monitor |

Next: move a motor — **[Servo control](servo_control)**.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [ROS 2 → Arduino](serial_ros_to_arduino) | [9 · Arduino & ESP32](platformio_intro) | [Servo Control](servo_control) |
