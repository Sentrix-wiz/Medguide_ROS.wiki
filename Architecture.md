# System Architecture

MedGuide-ROS is built around a rigorous **three-layer abstraction** model. By strictly decoupling User Interface from Mission Orchestration, and Orchestration from explicit Hardware Control, the system achieves maximum fault tolerance and modularity.

---

## 🏢 High-Level Architecture

### Layer 1: Dashboard Control Layer (UI)
- **Component**: PyQt5 Command Console (`dashboard.py`).
- **Responsibility**: Provides the human operator with high-level mission telemetry, state controls (Launch, Stop, Teleop), and a visual interface. It processes user intent and translates it into ROS2 Service Calls.

### Layer 2: Orchestration Layer (FSM)
- **Component**: `experiment_orchestrator` node.
- **Responsibility**: Manages the overarching system lifecycle. It acts as the ultimate authority on whether the system is transitioning from `OFFLINE` → `IDLE` → `AUTONOMOUS`. It dynamically spawns the heavy Nav2 subprocesses only when required by the UI state.

### Layer 3: Functional Robotics Layer (Execution)
- **Component**: Navigation Server, Safety Nodes, Telemetry Loggers.
- **Responsibility**: Translates orchestration directives into actuator movements, monitors `LaserScan` data for real-time safety, and handles localized path planning.

---

## 🔀 Module Interactions & Data Flow

Below is a detailed Mermaid diagram illustrating the asynchronous Service calls, Topic pub/subs, and Action interfaces binding the system together:

```mermaid
graph TD
    %% Dashboard Layer
    subgraph Layer 1: Command & Control
        A[Dashboard GUI PyQt5]
    end

    %% Orchestration Layer
    subgraph Layer 2: Mission Orchestration
        B(Experiment Orchestrator)
        C(Mission Scheduler)
    end

    %% Robotics Layer
    subgraph Layer 3: Functional Robotics
        D{Nav2 Stack AMCL/DWB}
        E[Obstacle Detector safety]
        F[Mission Logger / Diagnostics]
    end

    %% Hardware Layer
    subgraph Physical/Simulated Environment
        G[Gazebo / TurtleBot3]
    end

    %% Flow lines
    A == /set_mode Srv ==> B
    A == /run_experiment Srv ==> B
    B -. spawns subprocess .-> D
    
    A -- /cmd_vel overrides --> D
    
    C -- NavigateToPose Action --> D
    C -- Publishes /goal_result --> F
    
    E -- Reads /scan --> G
    E -- /emergency_stop --> C
    
    D -- Publishes /amcl_pose --> B
    D -- Publishes /odom --> F
    D -- Motor Commands --> G
    
    B -- /system_state --> A
```

---

## 🧠 ROS Node Communication

The internal communication relies heavily on custom messages defined in `medguide_msgs`. 

### Command Hierarchy
1. The **Dashboard** triggers the **Orchestrator** via a `/set_mode` service request (e.g., requesting the `AUTONOMOUS` mode).
2. The **Orchestrator** confirms `AMCL` localization is active, updates its internal state to `AUTONOMOUS`, and signals the **Mission Scheduler**.
3. The **Mission Scheduler** reads waypoints from `robot_params.yaml`, and sends a fully-formed `NavigateToPose` Action to the Nav2 `bt_navigator`.

### Safety Interlock Mechanism
The **Obstacle Detector** directly subscribes to `/scan` (LiDAR) and evaluates a tight geometric cone in front of the robot. 
- If a dynamic obstacle steps within `18cm`, it immediately publishes `True` to `/emergency_stop`.
- The **Mission Scheduler** subscribes to `/emergency_stop`. The millisecond it reads `True`, it *cancels* the active Nav2 Action goal and forces the robot to halt, disregarding the global planner's intent.

---

## 🔌 Hardware-Software Integration

MedGuide-ROS uses standard ROS2 `cmd_vel` (geometry_msgs/Twist) for kinematic control and `sensor_msgs/LaserScan` for spatial awareness.

- **Simulation**: Uses `gazebo_ros` plugins to artificially generate LiDAR sweeps and simulate differentially-driven wheel physics based on accurate URDF models.
- **Real Hardware**: The physical OpenCR board on the TurtleBot3 directly maps `/cmd_vel` to wheel encoder counts using a PID, while the LDS-01 LiDAR streams real-world 360-degree point clouds straight to the Obstacle Detector. Because the interface topics (`/scan`, `/cmd_vel`) are identical between Sim and Real, the logic nodes never need to know which environment they are operating within (`use_sim_time` handles timing differences transparently).
