🏠 [Home](Home) › [9 · Arduino & ESP32](platformio_intro) › **ESP32 over WiFi**

# 9 · ESP32 and ROS 2 over WiFi

The **ESP32** is a cheap microcontroller with **WiFi and Bluetooth** built in. With it, ROS 2 can talk to the board **without a cable**, using a **TCP socket** over the WiFi network.

| | Arduino Uno | ESP32 |
|-|-------------|-------|
| Processor | 8‑bit ATmega328P, 16 MHz | 32‑bit dual core, up to 240 MHz |
| Memory | 32 KB Flash, 2 KB RAM | 4 MB Flash, 520 KB RAM |
| Connectivity | Serial (USB) only | **WiFi** 802.11 b/g/n + Bluetooth / BLE |
| Logic voltage | 5 V | **3.3 V** |
| Choose it for | Learning, simple wired projects | Wireless robots, IoT, more computation |

> ⚠️ The ESP32 pins work at **3.3 V**. A 5 V signal (for example the ECHO pin of an HC‑SR04) needs a voltage divider.

---

## 1. How the connection works

```mermaid
flowchart LR
    subgraph PC["💻 Computer (ROS 2)"]
      N["wifi_transmitter /<br/>wifi_receiver node<br/>TCP CLIENT"]
    end
    subgraph ESP["📶 ESP32"]
      S["firmware<br/>TCP SERVER on port 8080"]
    end
    N -- "connect to ESP32_IP:8080<br/>then send / receive text lines" <--> S
```

- The **ESP32 is the server**: it joins your WiFi network, gets an **IP address** and waits for a connection on **port 8080**.
- The **ROS 2 node is the client**: it connects to that IP and port, then sends or receives text lines.
- Both must be on the **same WiFi network**.

> ⚠️ The ESP32 only supports **2.4 GHz** WiFi. University networks with a login web page (captive portals) or WPA2‑Enterprise do not work: use a phone hotspot or a home router.

---

## 2. PlatformIO project for the ESP32

**New Project** → board **AZ‑Delivery ESP‑32 Dev Kit C V4** (`az-delivery-devkit-v4`, a generic ESP32 DevKit) — or exactly your board — framework **Arduino**. Then complete **`platformio.ini`**:

<!-- code: ras_firmware/wifi_led/platformio.ini -->
```ini
[env:esp32dev]
platform = espressif32
board = az-delivery-devkit-v4
framework = arduino
monitor_speed = 115200
upload_speed = 921600
board_build.flash_mode = dio
lib_deps =
    WiFi
```

| Line | Meaning |
|------|---------|
| `platform = espressif32` | ESP32 family |
| `monitor_speed = 115200` | Serial monitor speed, same as `Serial.begin(115200)` |
| `upload_speed = 921600` | Faster uploads |
| `board_build.flash_mode = dio` | Flash memory mode compatible with most ESP32 boards |
| `lib_deps = WiFi` | The WiFi library (part of the ESP32 core; listing it makes the dependency explicit) |

> 💡 The ESP32 appears as `/dev/ttyUSB0` (CP210x or CH340 USB chip). If `Upload` hangs on `Connecting........`, hold the **BOOT** button of the board until the upload starts.

---

## 3. ROS 2 → ESP32: turn an LED on over WiFi

### 3.1 Firmware — project `wifi_led`

<!-- code: ras_firmware/wifi_led/src/main.cpp -->
```cpp
// ROS 2 -> ESP32 over WiFi: "1" turns the LED on, anything else turns it off.
// Use it with: ros2 run arduinobot_firmware wifi_transmitter --ros-args -p host:=<ESP32 IP>
#include <Arduino.h>
#include <WiFi.h>

const char* ssid = "YOUR_WIFI_NAME";          // <-- change: your WiFi network
const char* password = "YOUR_WIFI_PASSWORD";  // <-- change: its password
const int serverPort = 8080;

WiFiServer server(serverPort);    // the ESP32 waits for ROS 2 on port 8080
WiFiClient client;                // the connection with the ROS 2 node

const int LED_PIN = 2;            // on-board LED of most ESP32 DevKit boards

void connectWiFi() {
    WiFi.begin(ssid, password);
    Serial.print("Connecting to WiFi");
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }
    Serial.println("\nWiFi connected");
    Serial.print("IP Address: ");
    Serial.println(WiFi.localIP());   // <-- write this IP in the ROS 2 node (-p host:=...)
    server.begin();
    Serial.println("Server started");
}

void setup() {
    Serial.begin(115200);
    pinMode(LED_PIN, OUTPUT);
    connectWiFi();
}

void loop() {
    if (!client.connected()) {               // nobody connected yet?
        client = server.available();         // accept a new connection
        if (client) {
            Serial.println("Client connected");
        }
    }

    if (client && client.available()) {      // data waiting?
        int data = client.readStringUntil('\n').toInt();
        Serial.print("Received: ");
        Serial.println(data);
        if (data == 1) {
            digitalWrite(LED_PIN, HIGH);
        } else {
            digitalWrite(LED_PIN, LOW);
        }
    }
    delay(10);
}
```

1. Write **your** WiFi name and password.
2. **Upload** and open the **Monitor**:

   ```text
   Connecting to WiFi.....
   WiFi connected
   IP Address: 192.168.0.19
   Server started
   ```

3. **Write down the IP**: the ROS 2 node needs it.

| Part | What it does |
|------|--------------|
| `WiFi.begin(ssid, password)` + `while (WiFi.status() != WL_CONNECTED)` | Connect to the network; print a dot every 0.5 s while trying |
| `server.begin()` | Start listening on port 8080 |
| `client = server.available()` | Accept the ROS 2 node when it connects |
| `client.readStringUntil('\n').toInt()` | Read one line and convert it to a number |

### 3.2 ROS 2 node — `wifi_transmitter.py`

Create `arduinobot_firmware/arduinobot_firmware/wifi_transmitter.py`:

<!-- code: arduinobot_firmware/arduinobot_firmware/wifi_transmitter.py -->
```python
import socket                  # TCP/IP over WiFi

import rclpy
from rclpy.executors import ExternalShutdownException
from std_msgs.msg import String

node = None
esp32 = None


def msg_callback(msg):
    # Every message on /wifi/transmitter is sent to the ESP32, ending with a new line
    global node, esp32
    node.get_logger().info(f'Sending to ESP32: {msg.data}')
    esp32.sendall((msg.data + '\n').encode('utf-8'))   # the ESP32 reads until '\n'


def connect_to_esp32():
    global node
    host = node.get_parameter('host').value   # IP printed by the ESP32 in the Serial Monitor
    port = node.get_parameter('port').value
    connection = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    connection.connect((host, port))
    node.get_logger().info(f'Connected to the ESP32 at {host}:{port}')
    return connection


def main():
    global node, esp32
    rclpy.init()
    node = rclpy.create_node('wifi_transmitter')
    node.declare_parameter('host', '192.168.0.19')
    node.declare_parameter('port', 8080)
    esp32 = connect_to_esp32()
    node.create_subscription(String, 'wifi/transmitter', msg_callback, 10)

    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    esp32.close()
    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

| Python | Meaning |
|--------|---------|
| `socket.socket(socket.AF_INET, socket.SOCK_STREAM)` | A TCP/IP (IPv4) connection |
| `connection.connect((host, port))` | Connect to the ESP32 — like `serial.Serial(...)` opened the USB port |
| `esp32.sendall((msg.data + '\n').encode('utf-8'))` | Send the text **plus a line break**, because the ESP32 reads until `'\n'` |

### 3.3 Run it

Add both WiFi nodes to `setup.py`:

```python
            'wifi_transmitter = arduinobot_firmware.wifi_transmitter:main',
            'wifi_receiver = arduinobot_firmware.wifi_receiver:main',
```

```bash
cd ~/ras_ws
colcon build --symlink-install --packages-select arduinobot_firmware
source install/setup.bash
ros2 run arduinobot_firmware wifi_transmitter --ros-args -p host:=192.168.0.19     # YOUR ESP32 IP
```

```text
[INFO] [...] [wifi_transmitter]: Connected to the ESP32 at 192.168.0.19:8080
```

The serial monitor of the ESP32 prints `Client connected`. In another terminal:

```bash
ros2 topic pub --once /wifi/transmitter std_msgs/msg/String "data: '1'"     # LED ON
ros2 topic pub --once /wifi/transmitter std_msgs/msg/String "data: '0'"     # LED OFF
```

✅ The blue LED of the ESP32 (GPIO 2) turns on and off — no cable to the computer needed (power the ESP32 from a USB charger or a power bank).

---

## 4. ESP32 → ROS 2: publish data over WiFi

### 4.1 Firmware — project `wifi_counter`

Same `platformio.ini`. **`src/main.cpp`:**

<!-- code: ras_firmware/wifi_counter/src/main.cpp -->
```cpp
// ESP32 -> ROS 2 over WiFi: sends a counter once per second.
// Use it with: ros2 run arduinobot_firmware wifi_receiver --ros-args -p host:=<ESP32 IP>
#include <Arduino.h>
#include <WiFi.h>

const char* ssid = "YOUR_WIFI_NAME";          // <-- change: your WiFi network
const char* password = "YOUR_WIFI_PASSWORD";  // <-- change: its password
const int serverPort = 8080;

WiFiServer server(serverPort);    // the ESP32 waits for ROS 2 on port 8080
WiFiClient client;                // the connection with the ROS 2 node

int counter = 0;

void connectWiFi() {
    WiFi.begin(ssid, password);
    Serial.print("Connecting to WiFi");
    while (WiFi.status() != WL_CONNECTED) {
        delay(500);
        Serial.print(".");
    }
    Serial.println("\nWiFi connected");
    Serial.print("IP Address: ");
    Serial.println(WiFi.localIP());   // <-- write this IP in the ROS 2 node (-p host:=...)
    server.begin();
    Serial.println("Server started");
}

void setup() {
    Serial.begin(115200);
    connectWiFi();
}

void loop() {
    if (!client.connected()) {
        client = server.available();
        if (client) {
            Serial.println("Client connected");
        }
    }

    if (client && client.connected()) {
        client.println(counter);          // send the number + new line
        Serial.print("Sent: ");
        Serial.println(counter);
        counter++;
        delay(1000);                      // one message per second
    }
    delay(10);
}
```

The counter is only sent while the ROS 2 node is connected (`client.connected()`).

### 4.2 ROS 2 node — `wifi_receiver.py`

<!-- code: arduinobot_firmware/arduinobot_firmware/wifi_receiver.py -->
```python
import socket

import rclpy
from rclpy.executors import ExternalShutdownException
from std_msgs.msg import String

node = None
esp32 = None
publisher = None


def timer_callback():
    # Every 0.1 s: read what the ESP32 sent and publish one message per line
    global node, esp32, publisher
    try:
        data = esp32.recv(1024)               # bytes, e.g. b'7\r\n'
    except socket.timeout:
        return                                # nothing arrived this time
    if data == b'':
        node.get_logger().warn('The ESP32 closed the connection')
        return
    for line in data.decode('utf-8', errors='ignore').splitlines():
        line = line.strip()
        if line:
            msg = String()
            msg.data = line
            publisher.publish(msg)
            node.get_logger().info(f'Received from ESP32: {line}')


def connect_to_esp32():
    global node
    host = node.get_parameter('host').value
    port = node.get_parameter('port').value
    connection = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    connection.connect((host, port))
    connection.settimeout(0.05)               # recv() waits at most 50 ms
    node.get_logger().info(f'Connected to the ESP32 at {host}:{port}')
    return connection


def main():
    global node, esp32, publisher
    rclpy.init()
    node = rclpy.create_node('wifi_receiver')
    node.declare_parameter('host', '192.168.0.19')
    node.declare_parameter('port', 8080)
    esp32 = connect_to_esp32()
    publisher = node.create_publisher(String, 'wifi/receiver', 10)
    node.create_timer(0.1, timer_callback)

    try:
        rclpy.spin(node)
    except (KeyboardInterrupt, ExternalShutdownException):
        pass

    esp32.close()
    node.destroy_node()
    rclpy.try_shutdown()


if __name__ == '__main__':
    main()
```

| Detail | Why |
|--------|-----|
| `connection.settimeout(0.05)` | `recv()` waits at most 50 ms, so the timer callback never blocks the node |
| `except socket.timeout: return` | Nothing arrived this time: try again in the next tick |
| `data == b''` | The ESP32 closed the connection (reset, power off) |
| `splitlines()` | One `recv()` can bring several lines (`b'7\r\n8\r\n'`): publish each one |

### 4.3 Run it

```bash
ros2 run arduinobot_firmware wifi_receiver --ros-args -p host:=192.168.0.19
ros2 topic echo /wifi/receiver        # another terminal
```

```text
data: '12'
---
data: '13'
---
```

✅ One new number per second.

---

## 5. Troubleshooting

| Problem | Cause → fix |
|---------|-------------|
| The monitor prints dots forever | Wrong SSID/password, a 5 GHz network, or a network with a login page. Try a phone hotspot (2.4 GHz) |
| `ConnectionRefusedError` | The IP is right but the server is not ready: wait for `Server started`, check the port (8080) |
| `TimeoutError` / `No route to host` | Wrong IP, or computer and ESP32 on different networks. Check the IP in the serial monitor; `ping <ESP32 IP>` |
| It worked, then stopped after a reset | The ESP32 may get a **new IP** after restarting. Check the monitor again |
| Garbage in the monitor | `monitor_speed` ≠ `Serial.begin()` (both 115200) |
| `A fatal error occurred: Failed to connect to ESP32` on upload | Hold the **BOOT** button while uploading; close any monitor using the port |

## 6. Workshop

1. **Read a sensor and send it**: connect a sensor to the ESP32 (for example a potentiometer on GPIO 34 with `analogRead(34)` → 0…4095) and see the values with `ros2 topic echo /wifi/receiver`.
2. **Two LEDs over WiFi**: connect two LEDs (with 220 Ω resistors) and turn each one on/off with different commands (`"1"`, `"2"`, `"0"`).
3. **Two‑way**: combine both firmwares: the ESP32 sends sensor data **and** receives LED commands on the same connection (you will need one node that does both, or two connections on two ports).
4. **Several ESP32**: two boards on the same network, each with its own receiver node (`-p host:=...` and a different node name/namespace).

Next: [Hardware guides](hardware_guides) for your final project.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Servo Control](servo_control) | [9 · Arduino & ESP32](platformio_intro) | [Hardware Guides](hardware_guides) |
