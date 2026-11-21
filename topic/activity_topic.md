🏠 [Home](Home) › [3 · Topics](ROS-Topics) › **📝 Topics Activity**

# 📝 Activity 3 — Topics

Practice publishers and subscribers with `std_msgs`, `geometry_msgs` and turtlesim.

**Rules for all the exercises**

- Write every node in your package `ras_topics` (or a new package `topics_activity` with the same dependencies) and register it in `setup.py` ([how](integrate_topic)).
- Use the style of the course: functions + global variables, `rclpy.create_node`, `while rclpy.ok()` + `time.sleep()` for publishers, a callback + `rclpy.spin()` for subscribers. (Timers come in [module 5](timer) — you can use them later to improve your solutions.)
- For each exercise, deliver the code and a screenshot of both terminals running.

---

## Part 1 — `std_msgs`

### 1.1 Even or odd

| Node | Does |
|------|------|
| `number_publisher` | Publishes the integers 1, 2, 3 … 100 on `/numbers` (`std_msgs/msg/Int32`), one every 0.5 s, then stops |
| `parity_subscriber` | Prints `7 is odd`, `8 is even`… |

💡 `from std_msgs.msg import Int32`; the field is `msg.data`. Even numbers satisfy `n % 2 == 0`.

### 1.2 Shouting subscriber

| Node | Does |
|------|------|
| `greeting_publisher` | Publishes `"Hello from ROS 2 Jazzy!"` every second on `/greeting` (`String`) |
| `upper_subscriber` | Prints the message in UPPERCASE |

💡 Python: `text.upper()`.

---

## Part 2 — `geometry_msgs`

### 2.1 Vector magnitude

| Node | Does |
|------|------|
| `vector_publisher` | Publishes random vectors on `/vector` (`geometry_msgs/msg/Vector3`) every second |
| `magnitude_subscriber` | Prints the vector and its magnitude $\sqrt{x^2+y^2+z^2}$ |

💡 `import random` → `random.uniform(-5.0, 5.0)`; `import math` → `math.sqrt(...)`. The fields of a `Vector3` are **float**: assign `1.0`, not `1`.

### 2.2 Moving or turning?

| Node | Does |
|------|------|
| `twist_publisher` | Publishes `Twist` on `/cmd` every second: `linear.x = 1.0` always, and `angular.z` alternating `0.0` and `1.0` |
| `motion_subscriber` | Prints `Moving forward` when `angular.z == 0`, otherwise `Turning` |

---

## Part 3 — turtlesim

### 3.1 Square

Write `square_driver`: the turtle draws a **square** by publishing on `/turtle1/cmd_vel`.

💡 Move forward with `linear.x = 1.0` for 2 s (2 m), then stop and turn with `angular.z = 1.0` for $\frac{\pi}{2} \approx 1.57$ s (90°). Repeat 4 times. Publish every 0.1 s during each phase (`while` + `time.time()` to measure the elapsed time). The square will not be perfect — explain why in your report.

### 3.2 Where is the turtle?

Write `turtle_monitor`: subscribe to `/turtle1/pose` and print `x`, `y` and the heading in **degrees** (`math.degrees(msg.theta)`). Run it together with your `square_driver`.

### ⭐ Extra — Spiral

Make the turtle draw a **spiral**: keep `angular.z` constant and slowly increase `linear.x` every iteration. Stop before it hits the wall (check the pose: the window goes from 0 to ≈ 11).

---

## Part 4 — Radio stations (with the whole class)

Topics are like radio frequencies. Agree with your classmates on one `ROS_DOMAIN_ID` for this part.

### 4.1 Radio station (publisher)

1. Create `radio_station`: it publishes `String` messages on a topic named after a frequency, e.g. `/radio_1019` (101.9 MHz).
2. It has a **list of 5 phrases** (`"Good morning listeners!"`, `"Song A is playing"`…) and publishes **one every 10 s**, in order, starting again after the last one (the full cycle takes 50 s).
3. Make the frequency easy to change (a variable at the top of the file) and run **2 stations** at the same time on different frequencies.

💡 Running the same executable twice needs different node names: `ros2 run ras_topics radio_station --ros-args -r __node:=radio_1044`.

### 4.2 Radio (subscriber)

1. Create `radio_listener`: it subscribes to one frequency and prints `Radio [101.9] - Song A is playing`.
2. Listen to **your classmates'** stations, not only yours (`ros2 topic list` shows them).
3. At the end, open `rqt_graph` with the whole class connected and take a screenshot.

---

## Part 5 — Drawing polygons

### 5.1 Number to polygon

Write `polygon_drawer`:

1. It subscribes to `/polygon_edges` (`std_msgs/msg/Int32`). The number `n` is the number of edges.
2. When a number arrives, the turtle draws a **regular polygon** of `n` sides: move forward a fixed distance, turn $\frac{360°}{n}$ (in radians: $\frac{2\pi}{n}$), repeat `n` times.
3. Valid values: **3 to 10**. For any other value print a warning (`node.get_logger().warn(...)`) and do nothing.
4. Keep the sides short (≈ 1.5 m) so the turtle does not hit the walls.

Test it from the terminal:

```bash
ros2 topic pub --once /polygon_edges std_msgs/msg/Int32 "{data: 6}"
```

💡 This node is a subscriber **and** a publisher: create the `/turtle1/cmd_vel` publisher in `main()`, store it in a global variable, and use it inside the callback. While the callback is drawing (with `time.sleep`), new numbers wait in the queue — that is fine here.

---

## Deliverables

- Your package (zip or link to your repository) with all the nodes registered in `setup.py`.
- A PDF with: screenshots of each exercise, the `rqt_graph` of the radio part, and the answer of 3.1.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [Register, Build & Run](integrate_topic) | [3 · Topics](ROS-Topics) | [Services Overview](service_index) |
