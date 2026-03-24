# Hardware Integration

<div align="center">
  <img src="images/hardware_stack.png" alt="MedGuide-ROS Edge Compute" width="80%">
</div>

While the majority of development and algorithmic testing for MedGuide-ROS assumes the Gazebo Simulation `hospital.world`, the system is fully prepared for a zero-code transition to actual Robotics hardware.

The reference platform for the physical deployment of MedGuide-ROS is the **TurtleBot3 Burger**.

---

## 🤖 Physical Architecture

Physical deployment relies on a distributed computing architecture, leveraging ROS2 Data Distribution Service (DDS) over Wi-Fi.

### The Robot Embedded Stack
- **Microcontroller**: `OpenCR 1.0` board.
- **Responsibility**: Direct motor PID control, reading wheel encoder ticks (`/odom`), and IMU stabilization.
- **Edge Compute**: `Raspberry Pi 4 (4GB)`.
- **Responsibility**: Interfaces with OpenCR via `ttyACM0`, runs the `Micro-XRCE-DDS` agent, and publishes the ROS2 `/odom` and `/cmd_vel` bridges over the localized Wi-Fi.
- **Primary Sensor**: `LDS-01 360 Laser Distance Sensor (LiDAR)`. 

### The Remote Base Station
- **Compute Unit**: Developer PC (Ubuntu 22.04).
- **Responsibility**: Runs the heavy lifting—specifically the Navigation2 stack (`bt_navigator`), AMCL particle filters, the High-Level Orchestrator, and the PyQt5 GUI.

---

## 🌐 Communication Protocols

Hardware and Software are synced exclusively over standard ROS2 Topics. The system abstracts away hardware nuances through proper topic routing.

To ensure the Raspberry Pi and the Remote PC communicate seamlessly:

1. Both systems must be connected to the identical Subnet (e.g. Hospital 5GHz Router).
2. Both systems must export the same `ROS_DOMAIN_ID` variable in `~/.bashrc`.
```bash
export ROS_DOMAIN_ID=33
```
This forces all multicast discovery traffic into an isolated namespace, preventing collision with other AMR platforms in the facility.

---

## 🔄 Sim-to-Real Methodology

Deploying MedGuide-ROS algorithms to physical hardware is designed to be frictionless. However, specific configurations must be manually adjusted to account for real-world physics versus simulated perfection.

### 1. Disable `use_sim_time`
In simulation, ROS nodes subscribe to a `/clock` topic published by Gazebo. On a real robot, nodes must fall back to the Linux Kernel wall clock. Ensure all launch files unset sim time.
```xml
<param name="use_sim_time" value="false" />
```

### 2. SLAM Mapping vs `.world` File
In simulation, the `.pgm` grid map is generated natively against the Gazebo XML models. 
For hardware deployment, the robot must be manually driven (using `TELEOP` mode) via `slam_toolbox` to generate a real occupational grid map. The `nav2_params.yaml` `initial_pose` field must reflect the real-world X/Y pixel coordinates of the physical charging dock.

### 3. Noise & Safety Padding
In simulation, the `obstacle_detector_node.py` is configured with an `obstacle_threshold_m` of `0.18m`. 
On physical hardware, reflections, glossy hospital floors, and dynamic obstacles require a larger buffer. The hardware config `robot_params_real.yaml` increases this to `0.25m` to account for the physical footprint and momentum friction of the TurtleBot3.

```yaml
# robot_params_real.yaml
obstacle_detector:
  obstacle_threshold_m: 0.25
  clear_threshold_m: 0.35
```
