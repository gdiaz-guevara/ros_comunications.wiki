🏠 [Home](Home) › [9 · Arduino & ESP32](platformio_intro) › **Arduino Basics**

# 9 · Arduino Programming Basics

Every Arduino program is built from the same four blocks:

| # | Block | Job |
|---|-------|-----|
| 1 | `#include <Arduino.h>` | Load the toolbox (`pinMode`, `digitalWrite`, `delay`, `Serial`…) |
| 2 | Pin names | Choose which pins you use (e.g. `LED_BUILTIN`) |
| 3 | `setup()` | Runs **once** when the board turns on: configure pins and serial |
| 4 | `loop()` | Runs **forever**, again and again: the behavior of the board |

> 💡 In the Arduino IDE the `#include <Arduino.h>` line is hidden. In PlatformIO you write it explicitly — without it, the compiler does not know what `pinMode` means.

---

## 1. Pins

Pins are the metal connectors of the board: the way the microcontroller talks to the outside world.

| Pins | Name on the Uno | Use |
|------|-----------------|-----|
| **Digital** | D0 – D13 | Two states: ON (HIGH) or OFF (LOW). Pins marked **~** (3, 5, 6, 9, 10, 11) can also do **PWM** |
| **Analog** | A0 – A5 | **Read** voltages between 0 and 5 V (sensors) |
| **Power** | 5V, 3.3V, GND | Supply energy and close the circuit |

> ⚠️ D0 and D1 are the **serial pins** (RX/TX) shared with the USB cable. Do not connect anything to them while you talk to ROS 2.

### Digital vs analog

| | Digital | Analog |
|-|---------|--------|
| Values | Only 2: HIGH (5 V) or LOW (0 V) | Any value between 0 and 5 V |
| Real‑life example | A light switch | A dimmer knob |
| Read | `digitalRead(pin)` → 0 or 1 | `analogRead(pin)` → 0 … 1023 |
| Write | `digitalWrite(pin, HIGH/LOW)` | `analogWrite(pin, 0…255)` (PWM, only on ~ pins) |

### Inputs vs outputs

| INPUT — the Arduino **listens** | OUTPUT — the Arduino **acts** |
|----------------------------------|--------------------------------|
| Push button, temperature sensor, ultrasonic sensor, potentiometer | LED, buzzer, servo, motor driver |

Before using a pin, say which one it is, in `setup()`:

```cpp
pinMode(LED_BUILTIN, OUTPUT);   // OUTPUT, INPUT or INPUT_PULLUP (button without an external resistor)
```

### Voltage

| Function | Values | Voltage on the pin |
|----------|--------|--------------------|
| `digitalWrite()` | HIGH or LOW | 5 V or 0 V |
| `analogWrite()` | 0 … 255 | Average 0 … 5 V (127 ≈ 2.5 V) — PWM |
| `analogRead()` | 0 … 1023 | Reads 0 … 5 V (≈ 4.9 mV per step) |

> ⚠️ A pin gives at most about **20 mA**: enough for an LED (with a resistor), **not** for a motor. Motors need a driver ([hardware guides](hardware_guides)). The Uno works at **5 V**; the ESP32 at **3.3 V** — always check your board.

### `LED_BUILTIN`

The Uno has a small LED on the board, next to the letter **L**, connected to pin 13. `LED_BUILTIN` is the name for that pin: using the name instead of `13` makes the code work on other boards too.

### PWM: `analogWrite()`

The Uno cannot output a real analog voltage. It switches the pin ON and OFF very fast; the longer it stays ON (the **duty cycle**), the brighter an LED looks:

| `analogWrite` value | Duty cycle | LED |
|---------------------|-----------|-----|
| 0 | 0 % | Off |
| 64 | 25 % | Dim |
| 127 | 50 % | Medium |
| 255 | 100 % | Full |

> ⚠️ Pin 13 (`LED_BUILTIN`) has **no** PWM. To dim an LED, wire it to a ~ pin (e.g. 9) with a 220 Ω resistor.

---

## 2. First firmware: Blink

In the `blink_led` project, replace `src/main.cpp` with:

<!-- code: ras_firmware/blink_led/src/main.cpp -->
```cpp
#include <Arduino.h>

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);      // pin 13 (on-board LED) as output
}

void loop() {
    digitalWrite(LED_BUILTIN, HIGH);   // LED on
    delay(1000);                       // wait 1 second
    digitalWrite(LED_BUILTIN, LOW);    // LED off
    delay(1000);                       // wait 1 second
}
```

**Build** (✓) and **Upload** (→). ✅ The **L** LED blinks: one second on, one second off.

### How it runs

```mermaid
flowchart TB
    A["Power on / reset"] --> B["setup() — once<br/>pinMode(LED_BUILTIN, OUTPUT)"]
    B --> C["digitalWrite(HIGH) → LED ON"]
    C --> D["delay(1000) — wait 1 s"]
    D --> E["digitalWrite(LOW) → LED OFF"]
    E --> F["delay(1000) — wait 1 s"]
    F --> C
```

`delay()` uses **milliseconds**: `delay(1000)` = 1 second. While it waits, the Arduino does nothing else.

---

## 3. Cheat sheet

| Command | What it does | Values |
|---------|--------------|--------|
| `pinMode(pin, mode)` | Pin direction | `INPUT`, `OUTPUT`, `INPUT_PULLUP` |
| `digitalWrite(pin, v)` | Digital output | `HIGH` (5 V) / `LOW` (0 V) |
| `digitalRead(pin)` | Digital input | `HIGH` / `LOW` |
| `analogWrite(pin, v)` | PWM output (~ pins) | 0 – 255 |
| `analogRead(pin)` | Analog input (A0–A5) | 0 – 1023 |
| `delay(ms)` | Pause | milliseconds |
| `Serial.begin(baud)` | Open the serial port | 9600, 115200… |
| `Serial.println(x)` | Send `x` as text + new line | — |
| `Serial.available()` | How many received bytes are waiting | 0 = nothing |

## 4. Try it yourself

| Challenge | Hint |
|-----------|------|
| **Faster blink** | Change `delay(1000)` to `delay(200)` |
| **SOS** | 3 short, 3 long, 3 short blinks, then a pause |
| **Fade** | LED + 220 Ω resistor on pin 9; `analogWrite(9, i)` inside a `for` from 0 to 255 and back |

Next: control this LED **from ROS 2** — [ROS 2 → Arduino](serial_ros_to_arduino).

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Getting Started](platformio_intro) | [9 · Arduino & ESP32](platformio_intro) | [ROS 2 → Arduino](serial_ros_to_arduino) |
