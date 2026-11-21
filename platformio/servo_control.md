🏠 [Home](Home) › [9 · Arduino & ESP32](platformio_intro) › **Servo Control**

# 9 · Servo Control from ROS 2

**Goal:** publish an angle (`"90"`) on ROS 2 and move a servo motor. You reuse the [`transmitter` node](serial_ros_to_arduino) **without changes**: only the firmware is new.

```mermaid
flowchart LR
    T["ros2 topic pub<br/>/transmitter 'data: 90'"] --> N["transmitter node"]
    N -- "USB · 115200 baud · b'90'" --> A["Arduino<br/>serial_servo firmware"]
    A -- "pin 9 · pulse 1.5 ms" --> S["⚙️ servo at 90°"]
```

---

## 1. The servo motor

A servo does not spin freely: it **moves to an exact angle** (0° to 180°) and holds it, like the joint of a robot arm. Inside it has a motor, gears and a control circuit that compares the wanted angle with the real one.

| Wire color | Name | Connect to |
|------------|------|------------|
| Brown (or black) | GND | Arduino **GND** |
| Red | 5V (power) | Arduino **5V** |
| Orange (or yellow/white) | Signal | Arduino **pin 9** |

> 💡 Colors change between brands, the order does not: **dark = GND, red = power, light = signal**.

**Wire it with the USB cable unplugged.**

### How an angle becomes a signal

The signal wire carries a pulse every 20 ms; the **length of the pulse** is the angle:

| Pulse (Arduino `Servo` library) | Angle |
|-------|-------|
| ≈ 0.5 ms | 0° |
| ≈ 1.5 ms | 90° |
| ≈ 2.4 ms | 180° |

The `Servo` library generates the pulses: you only call `motor.write(angle)`.

### Safety checklist

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Nothing moves | Signal wire on the wrong pin | Orange wire on pin 9 (same as `SERVO_PIN`) |
| Servo twitches or the Arduino resets | Not enough power from USB | External 5 V supply, with its GND joined to the Arduino GND |
| Servo buzzes at the end | Angle out of its range | Send 0–180 (the firmware ignores other values) |
| Servo gets hot or smells | Red and brown swapped | **Unplug immediately** and check the wires |

> ⚠️ One small servo (SG90) can run from the Arduino 5V pin. **Bigger servos or several servos** need an external supply with a **common GND** — see [hardware guides](hardware_guides#appendix-c--several-servos).

---

## 2. The firmware

Create the PlatformIO project `serial_servo` (Arduino Uno). The `Servo` library is declared in **`platformio.ini`** with `lib_deps`; PlatformIO downloads it on the next build:

<!-- code: ras_firmware/serial_servo/platformio.ini -->
```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
monitor_speed = 115200
monitor_filters = send_on_enter
lib_deps =
    arduino-libraries/Servo@^1.2.2
```

**`src/main.cpp`:**

<!-- code: ras_firmware/serial_servo/src/main.cpp -->
```cpp
// ROS 2 -> Arduino: the received number is the servo angle (0-180).
// Use it with: ros2 run arduinobot_firmware transmitter
#include <Arduino.h>
#include <Servo.h>

unsigned int SERVO_PIN = 9;    // PWM pin for the servo signal (orange wire)
Servo motor;

void setup() {
    motor.attach(SERVO_PIN);   // attach the servo to pin 9
    Serial.begin(115200);
    Serial.setTimeout(1);
    motor.write(0);            // start at 0 degrees
}

void loop() {
    if (Serial.available()) {
        int x = Serial.readString().toInt();   // read the angle
        if (x >= 0 && x <= 180) {              // ignore values the servo cannot reach
            motor.write(x);                    // move the servo
        }
    }
    delay(100);
}
```

**Build** and **Upload**. Test it in the **Monitor**: type `90` + Enter → the servo moves to 90°. Close the monitor.

---

## 3. Move it from ROS 2

```bash
ros2 run arduinobot_firmware transmitter --ros-args -p host:=/dev/ttyACM0
```

```bash
ros2 topic pub --once /transmitter std_msgs/msg/String "data: '20'"
ros2 topic pub --once /transmitter std_msgs/msg/String "data: '90'"
ros2 topic pub --once /transmitter std_msgs/msg/String "data: '180'"
```

✅ The servo moves to each angle.

> 💡 The same `transmitter` node controlled an LED and now a servo: the **meaning** of the text is decided by the firmware. That is the power of keeping ROS (computer) and firmware (board) separated.

## 4. Try it

| Challenge | Hint |
|-----------|------|
| Sweep from ROS | Write a node that publishes 0, 10, 20 … 180 on `/transmitter`, one value every 0.2 s (use a timer) |
| Slider | `ros2 run rqt_publisher rqt_publisher` (install `ros-jazzy-rqt-publisher`) and publish on `/transmitter` from a GUI |
| Two servos | Send `"2,90"` (servo 2 to 90°). On the Arduino split the text at the comma: `s.indexOf(',')`, `s.substring(...)` |

Next: no more cables — **[ESP32 over WiFi](esp32_wifi)**.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Arduino → ROS 2](serial_arduino_to_ros) | [9 · Arduino & ESP32](platformio_intro) | [ESP32 over WiFi](esp32_wifi) |
