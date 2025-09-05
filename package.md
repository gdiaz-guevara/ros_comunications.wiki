## Creating Packages

To organize your code, ROS 2 uses **packages**.

### Command
```bash
ros2 pkg create <package_name> --build-type <build_type> --dependencies <deps>
```

### Key Options
- `--build-type` → `ament_cmake` or `ament_python`.  
- `--dependencies` → list of dependencies like `rclpy std_msgs`.  

### Example 1 – CMake Package
```bash
ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp std_msgs
```
This creates a C++ package with `CMakeLists.txt` and `package.xml`.

### Example 2 – Python Package
```bash
ros2 pkg create ras_topics --build-type ament_python --dependencies rclpy std_msgs
```
This creates a Python package with:
- `package.xml` → metadata.  
- `setup.py` → build configuration.  
- `ras_topics/` → folder where you put Python nodes.  

---

## Navigation

- [Back to Home](Home)  
- [Next: Publisher](publisher)