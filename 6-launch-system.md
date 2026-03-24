# Launch System

The MedGuide-ROS launch system is designed to orchestrate a complex graph of over 10 nodes, including the Gazebo simulation environment, the Nav2 navigation stack, and six custom functional nodes. The system utilizes a nested launch structure where high-level entry points compose lower-level hardware and simulation drivers.

The launch files are located within the `medguide_robot` package and are responsible for parameter distribution, lifecycle management, and environment configuration.

### Launch Hierarchy

The system follows a modular composition pattern. The `medguide_full.launch.py` acts as the master orchestrator, conditionally including simulation or hardware drivers depending on the deployment context.

| Launch File | Responsibility | Primary Nodes Launched |
| --- | --- | --- |
| `medguide_full.launch.py` | Full-stack integration | All custom nodes + Nav2 + Simulation |
| `gazebo_sim.launch.py` | Simulation environment | `gzserver`, `gzclient`, `robot_state_publisher` |
| `slam_mapping.launch.py` | Environment mapping | `async_slam_toolbox_node`, `rviz2` |

### System Composition Diagram

The following diagram illustrates how the launch files relate to the physical and logical entities of the robot system.

**Launch to Entity Mapping**

Sources: [README.md106-124](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L106-L124 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L106-L124") [README.md128-135](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L128-L135 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L128-L135")

### Core Components

#### 1. Full Stack Integration

The primary entry point for the autonomous system is `medguide_full.launch.py`. This file manages the sequencing of the functional robotics layer. It ensures that the safety layer (`obstacle_detector`) and the mission management layer (`mission_scheduler`, `experiment_orchestrator`) are initialized with the correct global parameters defined in `robot_params.yaml`.

For a deep dive into the initialization sequence and argument handling, see **[Full Stack Launch (medguide\_full.launch.py)](6.1-full-stack-launch-(medguide_full.launch.py).md "6.1-full-stack-launch-(medguide_full.launch.py).md")**.

#### 2. Simulation & Environment

The `gazebo_sim.launch.py` file encapsulates the physics engine and robot model spawning. It specifically targets the TurtleBot3 Burger model and loads the custom `hospital_floor.world`. This file is often called as a `GroupAction` or `IncludeLaunchDescription` within the full stack launch to provide the underlying "hardware" for the ROS2 nodes.

For details on the Gazebo setup and the SLAM workflow used to generate the hospital maps, see **[Gazebo Simulation Launch & SLAM Mapping](6.2-gazebo-simulation-launch-and-slam-mapping.md "6.2-gazebo-simulation-launch-and-slam-mapping.md")**.

### Parameter Distribution

The launch system serves as the central point for parameter injection. Parameters are sourced from two primary YAML files:

* `nav2_params.yaml`: Configures the navigation stack behaviors (AMCL, Costmaps, Planners).
* `robot_params.yaml`: Contains application-specific constants such as room coordinates (dock, room\_a, room\_b, room\_c) and safety thresholds.

**Code to Parameter Mapping**

Sources: [README.md88-95](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L88-L95 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L88-L95") [README.md165-170](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L165-L170 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L165-L170")

### Launch Workflow

The system is typically started via the `run_project.sh` script, which initializes the PyQt5 Dashboard. The Dashboard then interacts with the `experiment_orchestrator`, which manages the actual invocation of the launch files using Python's `subprocess` module to allow for dynamic starting and stopping of the ROS2 stack without killing the UI.

Sources: [README.md149-158](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L149-L158 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L149-L158") [README.md161-172](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L161-L172 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L161-L172")
