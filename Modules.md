# Modules & Interfaces

This page breaks down the structural codebase of MedGuide-ROS. It details where modules live, what they do, and the "API" definitions that bind them together.

---

## 📁 Folder Structure Overview

The repository is built natively as a ROS2 `colcon` workspace containing two distinct ROS2 packages.

```
MedGuide_ROS/
├── docs/                      # UI Mockups and Architecture Diagrams
├── experiments/               # Python analytics and N-trial batch scripts
│   └── analyze_results.py     # Parses CSV and outputs statistical significance
├── logs/                      # Data sink for the MissionLogger
├── maps/                      # Hospital occupancy grids (YAML/PGM)
├── worlds/                    # Gazebo Simulation `.world` files
└── src/
    ├── medguide_msgs/         # [Package] Custom Topics/Services
    └── medguide_robot/        # [Package] Core Logic and Python Nodes
        ├── config/            # nav2_params.yaml && robot_params.yaml
        ├── launch/            # medguide_full.launch.py (Entry point)
        ├── medguide_robot/    # The Python Nodes
        └── scripts/           # dashboard.py (PyQt5 GUI Entry point)
```

---

## 🧩 Responsibility of Modules

The `medguide_robot` package contains the functional logic for the hospital delivery system. It is composed of 6 distinct Python ROS2 Nodes:

- **1. Experiment Orchestrator (`experiment_orchestrator_node.py`)**: The supreme Finite State Machine (FSM). Manages the `subprocess.Popen` lifecycle of Nav2/Gazebo. Owns the `/set_mode` service.
- **2. Mission Scheduler (`mission_scheduler_node.py`)**: The routing dispatcher. Sends `NavigateToPose` actions to `bt_navigator` based on room targets from `robot_params.yaml`.
- **3. Obstacle Detector (`obstacle_detector_node.py`)**: The absolute safety observer. Parses `LaserScan` arrays directly into a geometric cone to trigger `/emergency_stop`.
- **4. Diagnostics (`diagnostics_node.py`)**: Periodically checks node liveness and packs it into a JSON string via `/system_health` for the UI Dashboard.
- **5. Sensor Monitor (`sensor_monitor_node.py`)**: Analyzes frequency rates of `/scan` and `/odom` to detect sensor brownouts.
- **6. Mission Logger (`mission_logger_node.py`)**: Writes `GoalResult` metrics to `logs/baseline.csv` for post-mission analysis.

---

## 🔌 API Documentation: Custom Interfaces

The MedGuide system abstracts ROS2 standard messages by utilizing its own highly-specific message format defined in the `medguide_msgs` package.

### 📡 Topics & Message Formats

The Dashboard and auxiliary nodes depend on three custom continuous telemetry streams:

#### `SystemState.msg`
Used to broadcast the overall health of the robot at a high frequency (10Hz).
```python
string mode             # "IDLE", "TELEOP", "AUTONOMOUS", "EXPERIMENT"
bool is_localized       # True once AMCL converges
bool emergency_stop     # True if Obstacle Detector trips
float32 battery_voltage # Simulated or Physical battery depth
```

#### `MissionStatus.msg`
Used to update the UI on current supply-dispatch status.
```python
string current_goal     # e.g., "room_a"
int32 goals_completed   # 0 to 4
int32 total_goals       # Length of the queue
float32 distance_m      # Cumulative Odometry distance driven
```

#### `GoalResult.msg`
Used strictly by the Mission Logger for CSV generation.
```python
string room_id          # e.g., "room_b"
bool success            # True if reached within tolerance
float32 duration_sec    # Path planning + Execution time
float32 path_efficiency # Actual Distance vs Straight-Line Cost
```

### 📞 Services & Endpoints

The GUI acts as a Service Client communicating with the Orchestrator Service Server.

#### `SetMode.srv`
Request a transition through the System FSM.
```python
# Request
string target_mode      # "LAUNCH", "SHUTDOWN", "TELEOP", "AUTONOMOUS"
---
# Response
bool success            # Acknowledged transition
string message          # Error reason if rejected (e.g. "Not Localized")
```

#### `RunExperiment.srv`
Trigger an overriding batch-run for $N$ trials.
```python
# Request
int32 num_trials        # e.g., 40
string config_name      # e.g., "baseline" or "inflation_085"
---
# Response
bool success            
string log_path         # Path to newly created CSV
```
