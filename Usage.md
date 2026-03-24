# Usage Guide

This guide covers how to run MedGuide-ROS, understand the runtime lifecycle, and engage with the PyQt5 Command Console.

---

## 🚀 How to Run the Project

MedGuide-ROS includes an automated bootstrap script that simplifies launching both the background daemon nodes and the visual GUI.

1. Ensure your workspace is built and sourced (`source install/setup.bash`).
2. Execute the primary run script from the root of the repository:

```bash
./run_project.sh
```

### What happens during launch?
1. The `run_project.sh` script starts the `experiment_orchestrator` in a hidden background process. At this point, the system is in the **OFFLINE** state.
2. The script launches the `dashboard.py` PyQt5 GUI application on your primary display.
3. No simulation or heavy processing occurs until you instruct the system to boot up via the GUI.

---

## 🖥️ Command Console (Dashboard UI)

The dashboard is your primary interface for directing the robot and reviewing telemetry. 

### Key Controls
- **🚀 LAUNCH STACK**: Clicks the `/set_mode` service requesting state **IDLE**. The orchestrator will dynamically spawn Gazebo, the Hospital Map, and the Nav2 stack. *(Note: This process takes 5-15 seconds depending on hardware).*
- **🕹️ TELEOP**: Activates manual keyboard override. Use the `W A S D` keys on your keyboard, or click the on-screen geometric D-Pad to manually drive the robot via `/cmd_vel`.
- **🤖 AUTONOMOUS**: Triggers the `mission_scheduler` to execute a single delivery run (Dock → Room A → B → C).
- **📊 BATCH RUN**: Triggers the `RunExperiment` service for $N$ trials. The robot will automatically reset to dock, execute the mission, log the CSV results, and repeat overnight sequentially.
- **🛑 SYSTEM SHUTDOWN**: Safely kills all underlying ROS2 Nav2 processes and returns the orchestrator to **OFFLINE**.

---

## ⚙️ Configuration Files

MedGuide-ROS behavior can be heavily customized without altering Python logic. Parameter tuning is done via the `yaml` files located in `src/medguide_robot/config/`.

### `robot_params.yaml`
Governs the high-level custom nodes:
- **`mission_scheduler`**: Defines the `[x, y, yaw]` coordinates for `room_a`, `room_b`, and `room_c`.
- **`obstacle_detector`**: Configures the `obstacle_threshold_m` (default: `0.18m`) and `clear_threshold_m` (default `0.25m`).
- **`experimenter`**: Defines the number of `total_trials` for a batch run.

### `nav2_params.yaml`
Governs the standard Nav2 stack:
- **`amcl`**: `alpha` motion noise models and particle filter limits (`max_particles: 2000`).
- **`global_costmap`**: `inflation_radius` which dictates how far the robot stays away from hospital walls.
- **`dwb_controller`**: Kinematic limits such as `max_vel_x` (default `0.22` m/s) and trajectory critic weights.

---

## 🔄 Runtime Behavior

1. **Phase 1: Startup**: Once launched, AMCL scatters particles around the `initial_pose`. The orchestrator will block autonomous requests until the robot is sufficiently localized.
2. **Phase 2: Execution**: The robot actively subscribes to Navfn planners. If a dynamic obstacle blocks a corridor, Nav2 will attempt to replan.
3. **Phase 3: E-Stop**: If a human steps immediately in front of the robot, the `obstacle_detector` forces a stop. You will see an **[E-STOP ACTIVE]** flashing warning on the dashboard. The robot will freeze until the obstacle clears the `clear_threshold_m`.
4. **Phase 4: Completion**: The logger outputs the success flag, elapsed time, and odometric distance to `logs/mission_results.csv`.
