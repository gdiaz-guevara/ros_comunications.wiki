🏠 [Home](Home) › **0 · Setup**

# ⚙️ Environment Setup

This page prepares your computer for **the whole course**. Do it once at the beginning and you will not need to install anything else later.

| Component | Version |
|-----------|---------|
| Operating system | Ubuntu 24.04 (Noble) |
| ROS 2 | **Jazzy Jalisco** |
| Embedded IDE (module 9) | VS Code + **PlatformIO IDE** extension |

> ⚠️ Other ROS 2 versions (Humble, Kilted…) work almost the same, but some commands and outputs change. If you use another version, expect small differences.

---

## 1. Install ROS 2 Jazzy

Follow the official guide: **https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html** and install **`ros-jazzy-desktop`** (it includes RViz, rqt and the demos).

Then make every new terminal "know" ROS 2:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

✅ **Checkpoint**

```bash
echo $ROS_DISTRO                  # → jazzy
ros2 run demo_nodes_py talker     # prints "Publishing: Hello World: 1, 2, 3..." — Ctrl+C to stop
```

---

## 2. Install the course tools

```bash
sudo apt update
sudo apt install -y \
  python3-colcon-common-extensions \
  ros-jazzy-turtlesim \
  ros-jazzy-rqt-graph \
  python3-serial
```

| Package | What it is | Used in |
|---------|------------|---------|
| `python3-colcon-common-extensions` | `colcon`, the tool that builds your packages | Module 2 onwards |
| `ros-jazzy-turtlesim` | A tiny 2D robot simulator (a turtle!) | Modules 1, 3, 4 |
| `ros-jazzy-rqt-graph` | Draws which nodes talk to which | Modules 1, 3 |
| `python3-serial` | **pyserial**, lets Python talk to the USB port | Module 9 |

✅ **Checkpoint**

```bash
ros2 run turtlesim turtlesim_node      # a window with a turtle appears — Ctrl+C to close it
```

---

## 3. Create your workspace and download the reference code

A **workspace** is the folder where your ROS 2 packages live ([module 2](workspace) explains it). It starts **empty**: during the course **you** will create the packages `ras_topics`, `ras_services`, `ras_custom_interface` and `arduinobot_firmware` inside it.

```bash
mkdir -p ~/ras_ws/src
cd ~/ras_ws
colcon build
echo "source ~/ras_ws/install/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

Download the **reference solution** of the course **outside** the workspace (in your home folder), to compare with your code when something does not work:

```bash
cd ~
git clone https://github.com/gdiaz-guevara/ros_comunications.git
```

> ⚠️ Do **not** clone the reference into `~/ras_ws/src`: it would contain packages with the same names as yours and `colcon` refuses to build two packages with the same name. If you want to run one reference package as it is, copy only that folder: `cp -r ~/ros_comunications/ras_topics ~/ras_ws/src/` (and do not create your own `ras_topics`).

✅ **Checkpoint**

```bash
ls ~/ras_ws                  # → build  install  log  src
ls ~/ros_comunications       # → arduinobot_firmware  ras_custom_interface  ras_firmware  ras_services  ras_topics ...
```

---

## 4. Use your own ROS_DOMAIN_ID (important in class!)

All the computers on the same WiFi network **see each other's topics**. In a classroom with 30 students that is chaos: your turtle receives your classmate's commands.

Give your computer its own "channel" with a number between **1 and 101** (for example, your list number):

```bash
echo "export ROS_DOMAIN_ID=17" >> ~/.bashrc     # use YOUR number
source ~/.bashrc
```

> 💡 Some activities ask you to talk **with** your classmates (for example the radio activity of module 3). For those, everybody uses the **same** `ROS_DOMAIN_ID` for a while.

---

## 5. VS Code and PlatformIO (needed for module 9)

1. Install VS Code: **https://code.visualstudio.com/** (download the `.deb` and open it, or `sudo snap install code --classic`).
2. PlatformIO needs Python's virtual environments:

   ```bash
   sudo apt install -y python3-venv
   ```

3. Open VS Code → **Extensions** (`Ctrl+Shift+X`) → search **PlatformIO IDE** → **Install**. Wait until it finishes (it downloads its tools the first time; it can take a few minutes).
4. An **alien head** icon appears on the left bar. That is PlatformIO.
5. Allow your user to use the USB serial ports (needed to talk to the Arduino), then **log out and log in again**:

   ```bash
   sudo usermod -a -G dialout $USER
   ```

✅ **Checkpoint** — after logging in again:

```bash
groups | grep dialout          # → ... dialout ...
```

The full PlatformIO tour is in [module 9](platformio_intro).

---

## 6. Every new terminal needs ROS

If a command says `ros2: command not found` or `Package 'xxx' not found`, the terminal was not sourced. Thanks to step 1 and step 3 this is automatic; if you skipped them, run:

```bash
source /opt/ros/jazzy/setup.bash
source ~/ras_ws/install/setup.bash
```

---

You are ready: continue with **[1 · ROS 2 Basics](ROS-Environments)**.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [🏠 Home](Home) | [0 · Setup](Environment-Setup) | [ROS 2 Basics](ROS-Environments) |
