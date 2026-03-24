# Troubleshooting Guide

When scaling complex ROS2 stacks, integration issues inevitably occur. The following index covers the most common exceptions triggered by MedGuide-ROS and their immediate resolution pathways.

---

## ❌ Common Errors

### 1. "Action Server `navigate_to_pose` not reachable"
**Symptom**: The Dashboard is set to `AUTONOMOUS`, but the robot sits still. The terminal logs `mission_scheduler_node: Action Server bt_navigator not found`.
**Root Cause**: The Nav2 Action Server crashed during Bootup.
**Fix Steps**: 
- Did you launch the Nav2 stack by clicking **🚀 LAUNCH STACK**?
- Ensure the Map `.yaml` file exists in `maps/hospital_map.yaml`. If Nav2 cannot locate a valid Occupancy Grid, it will safely shut down without broadcasting an Action port.
- Stop the system from the GUI and check for `RMW_IMPLEMENTATION` issues if running natively.

### 2. The Robot Twitches but Does Not Drive
**Symptom**: In `TELEOP`, overriding is extremely jittery.
**Root Cause**: Local costmap conflict. The `obstacle_detector` thinks it is constantly hitting an obstacle.
**Fix Steps**: 
- Monitor the `/emergency_stop` topic: `ros2 topic echo /emergency_stop`. If it toggles rapidly between `True` and `False`, the `clear_threshold_m` in `robot_params.yaml` is too low.
- Expand the hysteresis gap between `obstacle_threshold_m` (e.g., 0.18) and `clear_threshold_m` (e.g., 0.28).

### 3. "No Available Costmap Layers"
**Symptom**: During launch, Gazebo is blank, or the terminal returns `[component_container_isolated-1] Failed to read initial_pose parameter`.
**Root Cause**: Missing dependency for `gazebo_ros_pkgs`.
**Fix Steps**:
- Run: `sudo apt install ros-humble-gazebo-ros-pkgs`
- Re-run `rosdep update && rosdep install --from-paths src -y` to collect any newly added external dependencies.

### 4. PyQt5 Threading Warning
**Symptom**: `QThread: Destroyed while thread is still running` when closing the Dashboard.
**Root Cause**: Fast closure aborted the graceful ROS2 Executor cycle closing process.
**Fix Steps**:
- No fundamental failure. Ensure you hit **System Shutdown** in the GUI before clicking the 'X' on the window.

### 5. `ModuleNotFoundError: No module named 'medguide_msgs'`
**Symptom**: You trigger `ros2 run medguide_robot dashboard` and Python crashes immediately.
**Root Cause**: The custom interfaces have not been properly compiled or sourced.
**Fix Steps**:
As a standard ROS2 requirement, custom interfaces must be compiled first:
```bash
colcon build --packages-select medguide_msgs
source install/setup.bash
colcon build --packages-select medguide_robot
source install/setup.bash
```

### 6. Sim-To-Real Node Discovery Fails
**Symptom**: Your Remote PC Dashboard UI shows `OFFLINE` while the Raspberry Pi shows connected to WiFi.
**Root Cause**: DDS Router Configuration.
**Fix Steps**: 
- Both machines must explicitly declare the equivalent domain and permit multicast. Check both `.bashrc` files for: `export ROS_DOMAIN_ID=X`.
- Check if your router blocks UDP Multicasting (often disabled on enterprise networking like university Wi-Fi profiles). 

---
> **💡 Need More Help?**
> If your issue is not documented here, open a [Help Issue](https://github.com/Sentrix-wiz/Medguide_ROS/issues) with your exact `rqt_console` stack trace.
