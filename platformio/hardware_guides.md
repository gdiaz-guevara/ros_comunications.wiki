🏠 [Home](Home) › [9 · Arduino & ESP32](platformio_intro) › **Hardware Guides**

# 9 · Hardware Guides

Reference guides for the hardware of your [final project](platformio_activity). Each guide explains the idea, the wiring and a tested firmware.

> ⚠️ **Three rules for every circuit:** wire with the **USB cable unplugged**, **double‑check** every wire before powering on, and **join the GND** of every power source (Arduino, motor battery, servo supply).

---

## Appendix A — DC motors with the L298N driver

### Why a driver?

A DC motor needs much more current than an Arduino pin can give (≈ 20 mA). The **L298N** sits in between: the Arduino sends low‑power signals (the brain), the driver switches the big current (the muscle).

| Spec | Value |
|------|-------|
| Channels | 2 (motor A and motor B) |
| Motor supply | 5 – 35 V |
| Max current | 2 A per channel |
| Voltage drop | ≈ 1.4 – 2 V (lost as heat) |

> ⚠️ Never connect a motor directly to an Arduino pin: it can damage the board.

### Direction and speed (H-bridge)

Inside the L298N, each motor sits in an "H" of 4 switches. Closing different pairs reverses the current, so the motor spins the other way.

| IN1 | IN2 | ENA | Motor A |
|-----|-----|-----|---------|
| HIGH | LOW | HIGH or PWM | Forward |
| LOW | HIGH | HIGH or PWM | Reverse |
| LOW | LOW | HIGH or PWM | Brake |
| any | any | LOW (0) | Coasts to a stop |

`IN1/IN2` choose the **direction**; `ENA` sets the **speed** with PWM (`analogWrite` 0–255). Motor B works the same with `IN3`, `IN4`, `ENB`.

### Pinout and jumpers

| Group | Pins |
|-------|------|
| Motor outputs | `OUT1`+`OUT2` → motor A, `OUT3`+`OUT4` → motor B |
| Power | `+12V` = motor supply (5–35 V), `GND` = common ground, `+5V` = logic power |
| Control | `ENA`, `ENB` (speed, PWM), `IN1`–`IN4` (direction) |

| Jumper | Installed | Removed |
|--------|-----------|---------|
| 5 V regulator | The module makes its own 5 V from the motor supply (up to 12 V) | Required above 12 V: feed 5 V logic from outside |
| ENA / ENB | Motor always at full speed | Connect ENA/ENB to Arduino **PWM** pins for speed control |

### Wiring two yellow TT motors

| From | To | Purpose |
|------|----|---------|
| Motor A wires | `OUT1`, `OUT2` | Left motor |
| Motor B wires | `OUT3`, `OUT4` | Right motor |
| `ENA` | Arduino **D10** (PWM) | Speed of A (remove jumper) |
| `IN1` / `IN2` | Arduino **D9** / **D8** | Direction of A |
| `IN3` / `IN4` | Arduino **D7** / **D6** | Direction of B |
| `ENB` | Arduino **D5** (PWM) | Speed of B (remove jumper) |
| `+12V` and `GND` | Battery / 9 V supply `+` and `−` | Motor power |
| L298N `GND` | Arduino `GND` | **Common ground** |

The Arduino stays powered by USB; the battery only feeds the L298N.

| Supply | Voltage at the motor |
|--------|----------------------|
| 6 V (4 × AA) | ≈ 4 – 4.6 V |
| 7.4 V (2S LiPo) | ≈ 5.4 – 6 V |
| 9 V adapter | ≈ 7 – 7.6 V |

> ⚠️ Yellow TT gear motors are rated ≈ 3–6 V. With a 9 V supply keep `analogWrite` below ≈ 170 (65 %) or use a lower voltage.

### Firmware — forward, stop, reverse, stop

```cpp
#include <Arduino.h>

const int ENA = 10;   // Motor A speed (PWM)
const int IN1 = 9;    // Motor A direction
const int IN2 = 8;
const int IN3 = 7;    // Motor B direction
const int IN4 = 6;
const int ENB = 5;    // Motor B speed (PWM)

void setup() {
    pinMode(ENA, OUTPUT);
    pinMode(IN1, OUTPUT);
    pinMode(IN2, OUTPUT);
    pinMode(IN3, OUTPUT);
    pinMode(IN4, OUTPUT);
    pinMode(ENB, OUTPUT);
}

void loop() {
    // FORWARD at half speed
    digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
    digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
    analogWrite(ENA, 128);   analogWrite(ENB, 128);
    delay(2000);

    // STOP
    analogWrite(ENA, 0);     analogWrite(ENB, 0);
    delay(1000);

    // REVERSE at half speed
    digitalWrite(IN1, LOW);  digitalWrite(IN2, HIGH);
    digitalWrite(IN3, LOW);  digitalWrite(IN4, HIGH);
    analogWrite(ENA, 128);   analogWrite(ENB, 128);
    delay(2000);

    // STOP
    analogWrite(ENA, 0);     analogWrite(ENB, 0);
    delay(1000);
}
```

| `analogWrite` | Duty cycle | Result |
|---------------|-----------|--------|
| 0 | 0 % | Stopped |
| 128 | ≈ 50 % | Half speed |
| 191 | ≈ 75 % | Fast |
| 255 | 100 % | Full speed |

> 💡 Below ≈ 50–70 many motors only hum: the average voltage cannot beat friction. Test one motor at a time; if one spins backwards, swap its two wires.

### Driving a robot with two motors

| Movement | Left (A) | Right (B) |
|----------|----------|-----------|
| Forward | Forward | Forward |
| Backward | Reverse | Reverse |
| Turn left (gentle) | Slower or stopped | Forward |
| Turn right (gentle) | Forward | Slower or stopped |
| Spin left in place | Reverse | Forward |
| Spin right in place | Forward | Reverse |
| Stop | Stopped | Stopped |

**With ROS 2:** reuse the [`transmitter` node](serial_ros_to_arduino) and give each command a letter: `"F"` forward, `"B"` back, `"L"`, `"R"`, `"S"` stop. On the Arduino, read it with `Serial.readString()` and compare: `if (cmd == "F") { ... }`.

### L298N troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Motor does not spin | No motor supply, PWM too low, ENA/ENB not connected | Check `+12V`/`GND` and switch; raise PWM to 200–255; check jumper or PWM wire |
| Motor hums but does not turn | PWM too low or wheel jammed | Raise the value or free the wheel |
| Spins in one direction only | A direction pin is loose or wrong in code | Test IN1 and IN2 one at a time |
| Weak or slow | Supply too low (driver drops 1.4–2 V) | Use a supply ≈ 2 V above the motor voltage |
| Arduino resets when motors start | Current spike pulls the supply down | Arduino on USB, share only GND; capacitors (100 nF on each motor, 100–470 µF on the supply) |
| Erratic behavior | GND not shared | Join Arduino GND, L298N GND and battery `−` |
| No speed control | ENA/ENB jumper still on, or not on a PWM pin | Remove jumper; use pins 3, 5, 6, 9, 10 or 11 |

---

## Appendix B — Ultrasonic sensor HC-SR04

### How it measures distance

Like a bat: it sends an ultrasonic sound and listens for the echo.

1. **Trigger** — the Arduino sends a 10 µs pulse to `TRIG`.
2. **Ping** — the sensor emits an ultrasonic burst.
3. **Echo** — the sound bounces off an object and comes back.
4. **Measure** — `ECHO` stays HIGH as long as the sound traveled: more time = farther.

| Spec | Value |
|------|-------|
| Range | ≈ 2 – 400 cm |
| Supply | 5 V |
| Pins | `VCC`, `TRIG`, `ECHO`, `GND` |

> 💡 Works best on hard, flat surfaces facing it. Cloth, foam or very angled surfaces absorb or deflect the sound.

### Wiring

| Sensor | Arduino | Direction |
|--------|---------|-----------|
| `VCC` | 5V | Power |
| `TRIG` | D2 | Arduino **OUTPUT** |
| `ECHO` | D3 | Arduino **INPUT** |
| `GND` | GND | Ground |

> ⚠️ On an ESP32 (3.3 V) the 5 V `ECHO` signal needs a voltage divider (e.g. 1 kΩ + 2 kΩ).

### From time to distance

Sound travels at 340 m/s = 0.034 cm/µs, and it goes **and comes back**:

$$d\,[\text{cm}] = \frac{t\,[\mu s] \times 0.034}{2} \approx \frac{t}{59}$$

Example: an echo of 1180 µs → $1180 / 59 = 20$ cm.

### Firmware — project `ultrasonic`

<!-- code: ras_firmware/ultrasonic/src/main.cpp -->
```cpp
// HC-SR04 -> ROS 2: sends the distance in cm 10 times per second.
// Use it with: ros2 run arduinobot_firmware receiver
#include <Arduino.h>

const int Trigger = 2;     // TRIG pin (output)
const int Echo = 3;        // ECHO pin (input)

void setup() {
    Serial.begin(9600);
    pinMode(Trigger, OUTPUT);
    pinMode(Echo, INPUT);
    digitalWrite(Trigger, LOW);    // start quiet
}

void loop() {
    long t;    // echo time in microseconds
    long d;    // distance in centimeters

    digitalWrite(Trigger, HIGH);
    delayMicroseconds(10);         // a 10 us pulse starts the measurement
    digitalWrite(Trigger, LOW);

    t = pulseIn(Echo, HIGH);       // how long ECHO stays HIGH
    d = t / 59;                    // convert time to cm

    Serial.println(d);             // send the distance
    delay(100);                    // at least 60 ms between measurements
}
```

It prints one distance per line at 9600 baud, exactly like the counter of [Arduino → ROS 2](serial_arduino_to_ros). So, **with no change**:

```bash
ros2 run arduinobot_firmware receiver --ros-args -p host:=/dev/ttyACM0
ros2 topic echo /receiver          # distance in cm, as text
```

| You see | Meaning |
|---------|---------|
| Distance changes smoothly | Works. Move your hand closer and farther |
| `0` or very large numbers | No echo: object too far, too close (< 2 cm), soft or angled |
| Always `0` | Check `TRIG`/`ECHO` wires and 5V/GND |

---

## Appendix C — Several servos

### Why they need their own power

One SG90 can run from the Arduino 5V pin. Two or more moving together draw more current than USB can give: they twitch, and the Arduino resets or disconnects.

| Powered from the Arduino 5V | Powered from an external supply |
|-----------------------------|---------------------------------|
| ❌ Twitching, stalls, resets, risk for the USB port | ✅ Smooth movement; the Arduino only sends signals |

- Use a **regulated 5 V** supply (4.8–6 V) of **2 A or more**, or a suitable battery pack.
- **Join the supply GND with the Arduino GND.**
- Do **not** connect 9 V directly to the servo red wire.

### Wiring four servos

| Wire | Connects to | Shared? |
|------|-------------|---------|
| Red (power) × 4 | External supply `+` (5 V) | Yes, all together |
| Brown / black (GND) × 4 | External supply `−` **and** Arduino GND | Yes (common ground) |
| Signal servo 1 | Arduino D3 | No |
| Signal servo 2 | Arduino D5 | No |
| Signal servo 3 | Arduino D6 | No |
| Signal servo 4 | Arduino D9 | No |

A breadboard makes it easy: one rail for 5 V, one for GND. The Arduino 5V pin is **not** connected to the servos.

### Firmware — sweep four servos

Same `platformio.ini` as [`serial_servo`](servo_control#2-the-firmware) (with the `Servo` library):

```cpp
#include <Arduino.h>
#include <Servo.h>

Servo servo1;    // one Servo object per motor
Servo servo2;
Servo servo3;
Servo servo4;

void setup() {
    servo1.attach(3);    // signal pins
    servo2.attach(5);
    servo3.attach(6);
    servo4.attach(9);
}

void loop() {
    for (int i = 0; i <= 180; i++) {     // sweep 0 -> 180
        servo1.write(i);
        servo2.write(i);
        servo3.write(i);
        servo4.write(i);
        delay(10);                       // speed of the movement
    }
    for (int i = 180; i >= 0; i--) {     // sweep 180 -> 0
        servo1.write(i);
        servo2.write(i);
        servo3.write(i);
        servo4.write(i);
        delay(10);
    }
}
```

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Servos jitter or the Arduino resets | Not enough current | External 5 V ≥ 2 A, grounds joined |
| One servo does not move | Signal on the wrong pin | Match the `attach()` pin |
| None move | Supply off or GND not shared | Switch on; join GND |
| Too fast / too slow | `delay()` in the loop | Bigger delay = slower |

**Next step for a robot arm:** let ROS 2 choose the servo and the angle, e.g. the text `"2,90"` = servo 2 to 90°, and split it on the Arduino.

---

*Based on tutorials by OmArTronics (L298N), Naylamp Mechatronics (HC‑SR04) and CircuitDigest (multiple servos).*

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [ESP32 over WiFi](esp32_wifi) | [9 · Arduino & ESP32](platformio_intro) | [📝 Workshop & Final Project](platformio_activity) |
