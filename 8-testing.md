# Testing

The MedGuide-ROS test suite is designed to validate the core logic of the system's functional nodes without requiring a full Gazebo simulation or Nav2 stack to be active. The tests are located within the `src/medguide_robot/test/` directory and focus on the two most critical logical components: the Mission State Machine and the Obstacle Detection safety layer.

## Running Tests

The project utilizes the standard ROS2 `colcon` build and test toolchain. To execute the entire test suite, use the following commands from the workspace root:

## Test Architecture

The testing strategy relies on **logic extraction**. Instead of testing the ROS2 nodes as black boxes (which would require complex mocking of publishers/subscribers), the core algorithmic logic is extracted into pure Python classes or functions. This allows for rapid, deterministic unit testing.

### Logic vs. Middleware Separation

| Component | Logic Entity | Test File |
| --- | --- | --- |
| **Mission Scheduler** | `MissionStateMachine` | `test_mission_states.py` |
| **Obstacle Detector** | `find_closest_in_cone` | `test_obstacle_logic.py` |
| **Safety Layer** | `apply_hysteresis` | `test_obstacle_logic.py` |

The diagram below illustrates how the test suite interacts with the "Code Entity Space" by targeting these extracted logic blocks.

**Test Suite Mapping**

Sources: [README.md126-135](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L126-L135 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L126-L135") [src/medguide\_robot/test/test\_mission\_states.py](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/test/test_mission_states.py "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/test/test_mission_states.py") [src/medguide\_robot/test/test\_obstacle\_logic.py](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/test/test_obstacle_logic.py "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/test/test_obstacle_logic.py")

---

## Unit Test Coverage

### Mission State Machine Tests

These tests validate the Finite State Machine (FSM) that governs multi-room delivery. It ensures that transitions between `IDLE`, `NAVIGATING`, and `EMERGENCY_STOP` occur correctly based on goal results and safety signals. It also verifies the distance accumulation logic, ensuring that "teleportation" jumps (common in simulation resets) are filtered out and do not corrupt mission telemetry.

For details, see [Mission State Machine Tests](8.1-mission-state-machine-tests.md "8.1-mission-state-machine-tests.md").

### Obstacle Detector Logic Tests

These tests focus on the safety-critical LiDAR processing. They verify that the parametric cone filter correctly identifies obstacles within the robot's path while ignoring points behind the robot or outside the specified half-angle. Additionally, they validate the hysteresis logic used to prevent "flickering" emergency stops when an obstacle is right at the detection threshold.

For details, see [Obstacle Detector Logic Tests](8.2-obstacle-detector-logic-tests.md "8.2-obstacle-detector-logic-tests.md").

**Logical Data Flow for Safety Testing**

Sources: [src/medguide\_robot/test/test\_obstacle\_logic.py](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/test/test_obstacle_logic.py "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/src/medguide_robot/test/test_obstacle_logic.py")

---

## Continuous Integration Note

While this repository is configured for local testing via `colcon`, the clean separation of logic in the `test/` directory makes it compatible with standard CI/CD pipelines (e.g., GitHub Actions using `ros-tooling/setup-ros`).

Sources: [README.md147-155](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L147-L155 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/README.md#L147-L155") [.gitignore1-5](https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/.gitignore#L1-L5 "https://github.com/Sentrix-wiz/Medguide_ROS/blob/ac05bb27/.gitignore#L1-L5")
