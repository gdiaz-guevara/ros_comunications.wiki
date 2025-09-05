## Creating Executables

To run the nodes easily, we must declare executables in `setup.py`.

## Folder structure (where to put files)

```
ras_ws/
└── src/
    └── ras_topics/
        ├── package.xml
        ├── setup.py
        └── ras_topics/
            ├── __init__.py
            ├── publisher_py.py
            └── subscriber.py
```

- All Python scripts go in the `ras_topics/ras_topics/` folder.
- `__init__.py` must exist (can be empty).

---

### Example
```python
entry_points={
    'console_scripts': [
        'publisher_py = ras_topics.publisher_py:main',
        'subscriber = ras_topics.subscriber:main',
    ],
},
```

This allows running:
```bash
ros2 run ras_topics publisher_py
ros2 run ras_topics subscriber
```

---

## Build and Run

### Step 1 – Go to Workspace
```bash
cd ~/ros2_ws
```

### Step 2 – Build
```bash
colcon build
```

### Step 3 – Source the Workspace
```bash
source install/setup.bash
```

### Step 4 – Run the Publisher
```bash
ros2 run ras_topics publisher_py
```

### Step 5 – Run the Subscriber (in another terminal)
```bash
ros2 run ras_topics subscriber
```

You should see the messages being published and received.

---


## Navigation

- [Back to Home](Home)  
- [Back to Topics](ROS-Topics)  
- [Next: Activity](activity_topic)
