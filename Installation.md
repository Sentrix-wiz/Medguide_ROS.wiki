# Installation Guide

This guide walks you through setting up the MedGuide-ROS environment. The system is validated on **Ubuntu 22.04 LTS** leveraging **ROS2 Humble**.

---

## 📋 Prerequisites

Before cloning the repository, ensure your base operating system is up to date and ROS2 Humble is installed.

### System Software
- **OS**: Ubuntu 22.04 (Jammy Jellyfish)
- **Middleware**: ROS2 Humble Hawksbill
- **Python**: 3.10+

### Dependencies
Install the required ROS2 packages for Navigation2 and Gazebo simulation:

```bash
sudo apt update
sudo apt install -y ros-humble-navigation2 ros-humble-nav2-bringup
sudo apt install -y ros-humble-turtlebot3* ros-humble-gazebo-ros-pkgs
```

Install the Python libraries required for the Command Console GUI and data logging:

```bash
pip3 install pyqt5 pandas scipy
sudo apt install -y python3-pyqt5  # Alternatively use apt for PyQt5
```

---

## 🛠️ Step-by-Step Setup

The project uses the standard `colcon` build system native to ROS2.

### 1. Create the Workspace
Create a directory for the ROS2 workspace and clone the repository into the `src/` folder.

```bash
mkdir -p ~/medguide_ws/src
cd ~/medguide_ws/src
git clone https://github.com/Sentrix-wiz/Medguide_ROS.git
```

### 2. Resolve ROSDependencies
Use `rosdep` to ensure all hidden package dependencies declared in `package.xml` are installed.

```bash
cd ~/medguide_ws
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

### 3. Build the Packages
Compile the custom interfaces (`medguide_msgs`) and the core functional logic (`medguide_robot`). 
*Note: We build `medguide_msgs` first to ensure all internal C++ headers and Python bindings are generated before the robot package requires them.*

```bash
colcon build --packages-select medguide_msgs
colcon build --packages-select medguide_robot
```

### 4. Source the Environment
After a successful build, source the local setup file so the OS knows where to find the newly compiled nodes and launch files.

```bash
source install/setup.bash
```
> **💡 Pro Tip**: Add `source ~/medguide_ws/install/setup.bash` to your `~/.bashrc` to avoid running this on every new terminal instance.

---

## ⚙️ Environment Configuration

MedGuide-ROS utilizes the TurtleBot3 Burger configuration. Export the model explicitly so Gazebo and Nav2 spawn the correct physical footprint:

```bash
export TURTLEBOT3_MODEL=burger
```

*(Optional)* If you are operating on a shared network (like a university lab) and want to isolate your ROS2 traffic to prevent interference with other robots:

```bash
export ROS_DOMAIN_ID=33
```

**Next Step:** Head over to the **[Usage Guide](Usage.md)** to launch the project.
