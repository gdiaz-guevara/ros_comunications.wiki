🏠 [Home](Home) › **2 · Workspace & Packages**

# 2 · The Workspace

In ROS 2 all your code lives in **packages**, and all your packages live in a **workspace**: a normal folder with a `src/` subfolder.

```mermaid
flowchart LR
    SRC["src/<br/>📝 your code<br/>(you edit here)"] -- "colcon build" --> B["build/<br/>🔧 temporary files"]
    SRC -- "colcon build" --> I["install/<br/>📦 ready-to-run programs<br/>+ setup.bash"]
    SRC -- "colcon build" --> L["log/<br/>📄 build logs"]
    I -- "source install/setup.bash" --> T["🖥️ your terminal can<br/>ros2 run your nodes"]
```

---

## 1. Create the workspace

```bash
mkdir -p ~/ras_ws/src      # -p creates both folders at once
cd ~/ras_ws
```

```text
ras_ws/
└── src/
```

> 💡 The name `ras_ws` is only a convention of this course: a workspace can have any name.

---

## 2. Build it

Always build from the **root of the workspace** (`~/ras_ws`), **never** from inside `src/`:

```bash
cd ~/ras_ws
colcon build
```

```text
ras_ws/
├── build/      # intermediate files (you never touch them)
├── install/    # what ROS 2 actually runs + setup.bash
├── log/        # logs of each build
└── src/        # YOUR code
```

> ⚠️ Running `colcon build` inside `src/` creates a second `build/ install/ log/` inside `src/` and nothing works. If it happens, delete those three folders from `src/`.

Useful options:

| Command | When |
|---------|------|
| `colcon build --packages-select ras_topics` | Build only one package (much faster) |
| `colcon build --symlink-install` | Python files and launch files are **linked** instead of copied: when you edit a `.py` you do not need to rebuild (only when you add a **new** file or change `setup.py`) |

---

## 3. Source it

After building, tell the terminal where your packages are:

```bash
source ~/ras_ws/install/setup.bash
```

Do it **in every new terminal**, or once for all in `~/.bashrc`:

```bash
echo "source ~/ras_ws/install/setup.bash" >> ~/.bashrc
```

> 💡 **When must I source again?** After building a **new** package or adding a **new executable**, open a new terminal (or `source ~/.bashrc`). Otherwise `ros2 run` says `No executable found`.

---

## 4. Run your nodes

```bash
ros2 run <package_name> <executable_name>
```

For example, after module 3: `ros2 run ras_topics publisher`.

---

## 5. Clean and rebuild

If something strange happens (you renamed a package, deleted files, etc.), start from scratch. Your code in `src/` is safe:

```bash
cd ~/ras_ws
rm -rf build/ install/ log/
colcon build
```

---

## ✅ Summary

| Step | Command |
|------|---------|
| Create | `mkdir -p ~/ras_ws/src` |
| Build | `cd ~/ras_ws && colcon build` |
| Source | `source ~/ras_ws/install/setup.bash` |
| Run | `ros2 run <pkg> <exe>` |

Next: create your first package.

---

| ⬅️ Previous | Module | Next ➡️ |
|:--|:--:|--:|
| [📝 CLI Activity](Activity) | [2 · Workspace & Packages](workspace) | [Creating a Package](package) |
