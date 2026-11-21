🏠 [Home](Home) › **9 · Arduino & ESP32**

# 9 · PlatformIO and Arduino — Getting Started

Until now everything ran on your computer. Real robots also have **microcontrollers**: small boards that switch LEDs, read sensors and drive motors. In this module ROS 2 will **talk to an Arduino** (by USB) and to an **ESP32** (by WiFi).

```mermaid
flowchart LR
    subgraph PC["💻 Your computer"]
      R["ROS 2 nodes<br/>(Python, arduinobot_firmware)"]
    end
    subgraph MCU["🔌 Microcontroller"]
      F["Firmware<br/>(C++, PlatformIO)"]
    end
    R -- "USB serial (Arduino)<br/>or WiFi socket (ESP32)" <--> F
    F --> H["LED · servo · motors · sensors"]
```

Two programs work together: the **firmware** (C++) runs on the board, and a **ROS 2 node** (Python) on the computer translates between ROS topics and the board.

**Module pages**

| Page | You will… |
|------|-----------|
| **Getting started** (this page) | Install PlatformIO, create a project, build and upload |
| [Arduino programming basics](arduino_basics) | Understand an Arduino program and blink the LED |
| [ROS 2 → Arduino (serial)](serial_ros_to_arduino) | Turn the LED on/off from a ROS topic |
| [Arduino → ROS 2 (serial)](serial_arduino_to_ros) | Publish data from the Arduino on a ROS topic |
| [Servo control](servo_control) | Move a servo motor from ROS 2 |
| [ESP32 over WiFi](esp32_wifi) | Same ideas, without cables |
| [Hardware guides](hardware_guides) | DC motors (L298N), ultrasonic sensor (HC‑SR04), several servos |
| 📝 [Workshop & final project](platformio_activity) | Build a ROS‑controlled robot |

**You need:** an **Arduino Uno** (or compatible) with its USB cable, and for the WiFi part an **ESP32 DevKit**. A breadboard, LEDs, an SG90 servo and jumper wires for the exercises.

> 💡 No board yet? Practice the Arduino part in the browser with **[Tinkercad Circuits](https://www.tinkercad.com/circuits)** (free): it simulates an Arduino Uno, LEDs and servos.

---

## 1. What are Arduino and PlatformIO?

**Arduino** is an open‑source electronics platform: a board with a microcontroller plus a simple C++ library to control it. In this course the Arduino is:

- the **target** of our firmware,
- the **serial endpoint** that talks to ROS 2,
- the **actuator controller** (LEDs, servos, motors).

**PlatformIO** is a development environment for microcontrollers that works **inside VS Code**. Compared with the classic Arduino IDE:

| | PlatformIO |
|-|------------|
| Boards | Arduino, ESP32, STM32, Raspberry Pi Pico… with the same tool |
| Configuration | One text file per project, `platformio.ini` (board, libraries, speeds) |
| Libraries | Declared in `platformio.ini` and downloaded automatically |
| Tools | Build, upload, serial monitor, debugging, unit tests |
| Editor | VS Code: autocompletion, errors while you type, Git |

---

## 2. Install

Follow [Setup § 5](Environment-Setup#5-vs-code-and-platformio-needed-for-module-9):

1. `sudo apt install -y python3-venv`
2. VS Code → Extensions (`Ctrl+Shift+X`) → **PlatformIO IDE** → Install.
3. `sudo usermod -a -G dialout $USER`, then log out and in.

When the installation finishes, the **alien head** appears on the left bar of VS Code.

---

## 3. PIO Home and a new project

Click the **alien head** (1). PlatformIO opens **PIO Home**; click **+ New Project** (2):

![PIO Home: (1) PlatformIO icon, (2) New Project](images/platformio/pio_home.png)

> 💡 If PIO Home does not open, use the PlatformIO panel → **Quick Access → PIO Home → Open**.

The **Project Wizard** asks for a name (1) and a board. Type `Arduino Uno` in **Board** and choose **Arduino Uno** under *Atmel AVR* (2) — **not** "Arduino Uno Q" (3), which is a different board:

<p align="center"><img src="images/platformio/pio_wizard_board.png" alt="Project wizard: choose Arduino Uno under Atmel AVR" width="520"/></p>

The **Framework** becomes `Arduino` automatically. By default projects are saved in `~/Documents/PlatformIO/Projects`. To keep the course firmware together, **uncheck "Use default location"** and choose a folder, for example `~/ras_ws/src/ras_firmware`:

<p align="center"><img src="images/platformio/pio_wizard_location.png" alt="Project wizard: name, board, framework and location" width="520"/></p>

| Field | Value |
|-------|-------|
| (1) Name | `blink_led` |
| (2) Board | Arduino Uno |
| (3) Framework | Arduino |
| (4) Location | `~/ras_ws/src/ras_firmware` (uncheck *Use default location*) |

Click **Finish**. The first time, PlatformIO downloads the AVR compiler: wait until the notification disappears.

> ⚠️ If you keep firmware inside the ROS workspace, create an empty file `~/ras_ws/src/ras_firmware/COLCON_IGNORE` so `colcon build` skips that folder.

---

## 4. Project structure

```text
blink_led/
├── .pio/              # build output (generated, never edit, never commit)
├── .vscode/           # VS Code settings (generated)
├── include/           # your .h header files (optional)
├── lib/               # your own private libraries (optional)
├── src/
│   └── main.cpp       # ⭐ YOUR PROGRAM
├── test/              # unit tests (optional)
└── platformio.ini     # ⭐ PROJECT CONFIGURATION
```

### `platformio.ini`

<!-- code: ras_firmware/blink_led/platformio.ini -->
```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
monitor_speed = 9600
monitor_filters = send_on_enter
```

| Line | Meaning |
|------|---------|
| `[env:uno]` | An *environment*: one board configuration. Its name appears in the PlatformIO tasks |
| `platform = atmelavr` | The family of microcontrollers (AVR, the chip of the Uno) |
| `board = uno` | The exact board |
| `framework = arduino` | Use the Arduino library (`pinMode`, `digitalWrite`, `Serial`…) |
| `monitor_speed = 9600` | Speed of the serial monitor: must match `Serial.begin(...)` in the code |
| `monitor_filters = send_on_enter` | In the serial monitor, what you type is sent when you press **Enter** |

> 💡 The wizard only writes the first four lines; add the two `monitor_` lines yourself.

---

## 5. Build, upload and monitor

Click the **alien head** (1) to see the **Project Tasks** (2). The same actions are on the **bottom bar** (3): ✓ Build, → Upload, 🗑 Clean, 🧪 Test, 🔌 Serial Monitor.

![PlatformIO Project Tasks, bottom toolbar and a successful build](images/platformio/pio_project_tasks.png)

| Task | Shortcut | What it does |
|------|----------|--------------|
| **Build** | `Ctrl+Alt+B` | Compiles. The terminal ends with **`[SUCCESS]`** (4) and shows how much RAM and Flash the program uses |
| **Upload** | `Ctrl+Alt+U` | Builds if needed and **flashes** the program into the board through USB |
| **Monitor** | — | Opens the **serial monitor**: see what the board prints, type and send text |
| **Upload and Monitor** | — | Both at once |
| **Clean** | — | Deletes the build output (use it if something strange happens) |
| **Devices** | — | Lists the serial ports: the Arduino Uno usually appears as **`/dev/ttyACM0`** |

> 💡 To find the port of your board: run `ls /dev/tty*` **before** and **after** plugging it in. The new name is your board (`/dev/ttyACM0`, `/dev/ttyUSB0`…).

### From the terminal (optional)

PlatformIO also has a command‑line tool. Inside a project folder:

```bash
~/.platformio/penv/bin/pio run                  # build
~/.platformio/penv/bin/pio run -t upload        # upload
~/.platformio/penv/bin/pio device monitor       # serial monitor (Ctrl+C to exit)
```

---

## 6. Reference code

All the firmware of this module is in the course repository, one PlatformIO project per folder:

| Folder (`ros_comunications/ras_firmware/`) | Board | Used in |
|---------------------------------------------|-------|---------|
| `blink_led` | Uno | [Arduino basics](arduino_basics) |
| `serial_led` | Uno | [ROS 2 → Arduino](serial_ros_to_arduino) |
| `serial_counter` | Uno | [Arduino → ROS 2](serial_arduino_to_ros) |
| `serial_servo` | Uno | [Servo control](servo_control) |
| `ultrasonic` | Uno | [Hardware guides](hardware_guides#appendix-b--ultrasonic-sensor-hc-sr04) |
| `wifi_led`, `wifi_counter` | ESP32 | [ESP32 over WiFi](esp32_wifi) |

To open one: **PIO Home → Open Project** → select the folder.

Next: **[Arduino programming basics](arduino_basics)**.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 Integration Activity](activity_custom) | [9 · Arduino & ESP32](platformio_intro) | [Arduino Basics](arduino_basics) |
