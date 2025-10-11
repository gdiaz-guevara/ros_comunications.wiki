## Launch Files

### 🚀 What Are Launch Files?
Launch files orchestrate **multi-node systems** — they define which nodes to start, with what parameters, and how they connect.

**Launch File Example:**
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(package='ras_topics', executable='ras_publisher', output='screen'),
        Node(package='turtlesim', executable='turtlesim_node', output='screen')
    ])
```

**Run:**
```bash
colcon build --packages-select my_robot_launch
source install/setup.bash
ros2 launch my_robot_launch example_launch.py
```

---

1. In the ras_topics include the launch file folder
```bash
cd ~/ras_ws/src/ras_topics
mkdir launch
```

2. Modify the setup.py file
```python
from setuptools import find_packages, setup
import os
from glob import glob

package_name = 'ras_topics'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'), glob(os.path.join('launch','*launch.[pxy][yma]*'))),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='gabriel',
    maintainer_email='gabrieldiaz85@hotmail.com',
    description='TODO: Package description',
    license='TODO: License declaration',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'ras_publisher = ras_topics.publisher:main',
            'ras_subscriber = ras_topics.subscriber:main'
        ],
    },
)
```
3. Create a new file named my_launch.launch.py and include the following:
```python
from launch import LaunchDescription
from launch_ros.actions import Node
def generate_launch_description():
    return LaunchDescription([
        Node(
            package="ras_topics",
            executable="ras_publisher",
            name="my_example",
            output="screen",
            parameters=[{'battery_level': 0.00001}]
        ),
        Node(
            package="turtlesim",
            executable="turtlesim_node",
            name="tortuga",
            output="screen"
        )
    ])

```



4. Build and launch file
```bash
cd ~/ras_ws
colcon build
source install/setup.bash
```

```bash
ros2 launch ras_topics my_launch.launch.py
```

## Navigation

- [Back to Home](Home)
- [Back: Parameter](parameter)
- [Next: Activity](activity_custom)