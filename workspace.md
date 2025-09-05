# ROS 2 Jazzy – Creating a Workspace

In ROS 2, all your packages live inside a **workspace**.

---

## 1. Create the Workspace

```bash
# Go to your home directory
cd ~

# Create the workspace and src folder
mkdir -p ras_ws/src

# Move into the workspace
cd ras_ws
```

Now the structure looks like this:

```
ras2_ws/
 └── src/
```

---

---

## 2. Build the Workspace

From the **root of the workspace** (not inside `src`):

```bash
cd ~/ras_ws
colcon build
```

---

## 3. Source the Workspace

After building, you must **source the setup file** to use your packages:

```bash
source install/setup.bash
```

To make this automatic, add it to your `~/.bashrc`:

```bash
echo "source ~/ras_ws/install/setup.bash" >> ~/.bashrc
```

---

## 4. Run Your Nodes

Once the workspace is sourced, you can run your packages:

```bash
ros2 run my_py_pkg my_node
```

---

## 5. Cleaning the Workspace

If you want to clean and rebuild:

```bash
cd ~/ras_ws
rm -rf build/ install/ log/
colcon build
```

---

## ✅ Summary

1. Create workspace → `mkdir -p ~/ros2_ws/src`
2. Build → `colcon build`
3. Source → `source install/setup.bash`
4. Run nodes with `ros2 run`

---

Now you have a working ROS 2 Jazzy workspace!

## Navigation

- [Back to Home](Home)