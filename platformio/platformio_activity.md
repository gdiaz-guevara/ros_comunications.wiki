🏠 [Home](Home) › [9 · Arduino & ESP32](platformio_intro) › **📝 Workshop & Final Project**

# 📝 Activity 9 — Workshop and Final Project

## Part 1 — Workshop (in class)

Warm‑up exercises with the code of this module. Show each one working to the instructor or a monitor.

| # | Exercise | Starting point |
|---|----------|----------------|
| 1 | **SOS**: the LED blinks S‑O‑S (3 short, 3 long, 3 short) | [`blink_led`](arduino_basics) |
| 2 | **Blink on command**: sending `"2"` on `/transmitter` blinks the LED 3 times | [`serial_led`](serial_ros_to_arduino) + `transmitter` |
| 3 | **Potentiometer to ROS**: a potentiometer on A0, its value on `/receiver` | [`serial_counter`](serial_arduino_to_ros) + `receiver` |
| 4 | **Distance to ROS**: the HC‑SR04 distance on `/receiver`; then a node that subscribes to it and logs `TOO CLOSE` below 15 cm | [`ultrasonic`](hardware_guides#appendix-b--ultrasonic-sensor-hc-sr04) |
| 5 | **Servo sweep from ROS**: a node with a timer publishes 0…180…0 on `/transmitter` | [`serial_servo`](servo_control) |
| 6 | **WiFi LEDs**: two LEDs on the ESP32 controlled from `/wifi/transmitter` | [`wifi_led`](esp32_wifi) |
| 7 | **Two‑way**: the board sends a sensor value **and** receives LED commands | Serial or WiFi |

---

## Part 2 — Final project: a ROS-controlled robot

Build a **physical robot** controlled with ROS 2, with **bidirectional communication** between ROS 2 and a microcontroller programmed with **PlatformIO**.

**Team rules**

- Individual or teams of **maximum 3 students**.
- Each team chooses **one** option.
- Core requirements for every option: a working physical robot, firmware written with PlatformIO, ROS 2 nodes that control it, a GitHub repository with a README, and a demo video (≤ 5 min).

### Option A — Differential drive robot with an ultrasonic sensor

A wheeled robot fully controlled through ROS 2 that stops by itself in front of obstacles.

| Requirement | Details |
|-------------|---------|
| Movement | Forward, backward, turn left, turn right, stop |
| Obstacle detection | HC‑SR04 in front; **automatic stop** when an obstacle is close |
| ROS interface | Topic `robot_cmd` for movement commands |
| Communication | Serial (Uno) or WiFi socket (ESP32) |

💡 [L298N guide](hardware_guides#appendix-a--dc-motors-with-the-l298n-driver) · [HC‑SR04 guide](hardware_guides#appendix-b--ultrasonic-sensor-hc-sr04). The automatic stop can live in the firmware (fastest) or in a ROS node that reads the distance — explain your choice.

### Option B — Robotic arm with gripper

A multi‑joint arm controlled through ROS 2 topics.

| Requirement | Details |
|-------------|---------|
| Joints | At least **3 servos** |
| Gripper | Opens and closes on command |
| ROS interface | `joint_cmd` — joint angles (e.g. `std_msgs/msg/Float32MultiArray` or your own message); `gripper_cmd` — `String` `'open'` / `'close'` |
| Communication | Serial |

💡 [Several servos guide](hardware_guides#appendix-c--several-servos) — servos need an **external 5 V supply**.

### Option C — Free design

Your own robot idea: a robotic hand, a boat, a line follower… **Minimum:** at least one motor or servo controlled through ROS, a clear robotic purpose (not only sensors and LEDs), the same deliverables. The team supplies all materials, and the idea must be **approved before building**.

---

## Deliverables

| # | Deliverable | Details |
|---|-------------|---------|
| 1 | **Physical robot** | Meets the requirements of your option; demonstrated **live** |
| 2 | **GitHub repository** | Firmware (PlatformIO) and ROS 2 packages; all source files |
| 3 | **README.md** | How to wire, flash and run everything (see below) |
| 4 | **Demo video** | ≤ 5 minutes, linked in the README |

### Recommended repository structure

```text
my-robot-project/
├── README.md
├── firmware/                 # PlatformIO project
│   ├── platformio.ini
│   └── src/
│       └── main.cpp
├── ros2_ws/
│   └── src/
│       └── my_robot_pkg/
│           ├── package.xml
│           ├── setup.py
│           └── my_robot_pkg/
│               ├── __init__.py
│               └── controller.py
└── media/
    ├── wiring_diagram.png
    └── demo.mp4 (or a link)
```

Do **not** commit `.pio/`, `build/`, `install/`, `log/` or big binary files — add them to `.gitignore`.

### README checklist

- [ ] Title and description: what the robot does
- [ ] Hardware list and **wiring diagram** (a photo of a clear drawing is fine; [Tinkercad](https://www.tinkercad.com/circuits) or [Fritzing](https://fritzing.org/) are better)
- [ ] Software prerequisites (ROS 2 Jazzy, PlatformIO)
- [ ] How to build and upload the firmware
- [ ] How to build and run the ROS 2 nodes (with the exact commands and parameters)
- [ ] Topics and message formats (e.g. `robot_cmd`: `"F"`, `"B"`, `"L"`, `"R"`, `"S"`)
- [ ] Link to the demo video

Example:

````markdown
# My Robot Project

## Description
A differential robot that drives with ROS 2 commands and stops in front of obstacles.

## Hardware
- Arduino Uno, L298N motor driver, 2 TT motors, HC-SR04, 6 V battery pack

## Setup
1. Clone this repository
2. Open `firmware/` in VS Code with PlatformIO and click Upload

## Running the ROS 2 nodes
```bash
cd ros2_ws
colcon build && source install/setup.bash
ros2 run my_robot_pkg controller --ros-args -p host:=/dev/ttyACM0
ros2 topic pub --once /robot_cmd std_msgs/msg/String "data: 'F'"
```

## Demo video
[Watch here](https://link-to-video)
````

### Quick commands

```bash
pio run --target upload                 # build and upload firmware (inside the PlatformIO project)
cd ~/ras_ws && colcon build && source install/setup.bash
ros2 run <pkg> <node> --ros-args -p host:=/dev/ttyACM0
ros2 topic list
ros2 topic echo /robot_cmd
```

## References

- [ROS 2 Jazzy documentation](https://docs.ros.org/en/jazzy/) · [Writing a simple publisher and subscriber (Python)](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html)
- [PlatformIO documentation](https://docs.platformio.org/) · [Arduino framework in PlatformIO](https://docs.platformio.org/en/latest/frameworks/arduino.html)
- [GitHub: basic writing and formatting syntax (Markdown)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Hardware Guides](hardware_guides) | [9 · Arduino & ESP32](platformio_intro) | [🏠 Home](Home) |
