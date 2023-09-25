From a high-level standpoint, the planner consists of a core planning module (`evaluate.py` script) and ROS-dependent environment wrappers (`rotors_wrapper.py` for Gazebo-RotorS simulator, `flightmare_wrapper.py` for Flightmare simulator, and `realtime_ros_wrapper_infogain_ardupilot.py` for running in [LMF hardware](https://github.com/ntnu-arl/lmf_gazebo_models#details))

## Input Interface

The list of waypoints is specified in `WAYPOINT_FILE` in `config.py`. We provide some example waypoint files in the `waypoints` folder.

The following services can be used to interact with the planner:
- `start_planner` (type `std_srvs/Empty`): start the planner
- `stop_planner` (type `std_srvs/Empty`): stop the planner
- `set_goal_dir` ([custom type](https://github.com/ntnu-arl/lmf_planner_srvs_msgs/blob/main/srv/set_goal_dir.srv)): if the waypoint list is not specified (or empty), use this service to change the desired goal direction of the robot (unit: rad)

### Subscribed topics in sim (specified in `config.py`)
- `SIM_DEPTH_TOPIC`: the topic of the depth image in the simulator, type `sensor_msgs/Image`, unit: meters
- `SIM_ODOM_TOPIC`: the topic of the robot's odometry in the world frame in the simulator (for calculating the unit goal vector and checking if the robot has reached the waypoints), type `nav_msgs/Odometry`
- `SIM_IMU_TOPIC`: the IMU topic in the simulator, type `sensor_msgs/Imu`
- `SIM_MASK_TOPIC`: the interestingness mask topic in the simulator for visually attentive navigation task, type `sensor_msgs/Image`. This mask is used only when PLANNING_TYPE >= 2. The detection mask is such that each pixel of the depth image is associated with a value from 0 (lowest) to 255 (highest) based on its interestingness.
- `SIM_LATENT_TOPIC`: the latent_vector topic in the simulator when using PLANNING_TYPE = 1, type `std_msgs/Float32MultiArray`

### Subscribed topics in the real robot (specified in `config.py`)
- `ROBOT_DEPTH_TOPIC`: the topic of the depth image, type `sensor_msgs/Image`, depth unit: mm
- `ROBOT_ODOM_TOPIC`: the topic of the robot's odometry in the world frame (for calculating the unit goal vector and checking if the robot has reached the waypoints), type `nav_msgs/Odometry`
- `ROBOT_MASK_TOPIC`: the interestingness mask topic for visually attentive navigation task, type `sensor_msgs/Image`. This mask is used only when PLANNING_TYPE >= 2. The detection mask is such that each pixel of the depth image is associated with a value from 0 (lowest) to 255 (highest) based on its interestingness.
- `ROBOT_LATENT_TOPIC`: the latent_vector topic when using PLANNING_TYPE = 1, type `std_msgs/Float32MultiArray`

## Output Interface

The planner published the following topics (specified in `config.py`) to interface with the low-level controller:

- `SIM_CMD_TOPIC`: the command topic in the simulator, type `geometry_msgs/Twist`, containing: 3D velocity command in vehicle frame (yaw-rotated world frame) + reference yaw angle (**Note**: we use `angular.z` field to save the reference yaw angle!). 
- `ROBOT_CMD_TOPIC`: the command topic in the real robot, its type and content are mentioned above.

You can use [this node](https://github.com/ntnu-arl/lmf_gazebo_models/blob/dd31ff13495e9f5548f5cbf7dd00235a6a82233f/rmf_sim/launch/rmf_sim.launch#L53-L67) to convert the `[SIM/ROBOT]_CMD_TOPIC` message to [RollPitchYawrateThrust message](http://docs.ros.org/en/indigo/api/mav_msgs/html/msg/RollPitchYawrateThrust.html) or [this node](https://github.com/ntnu-arl/lmf_launch/blob/fd378c8c821e573b33025029f94aaaec0724584d/launch/lmf_controller_apm.launch#L1-L11) to convert the `[SIM/ROBOT]_CMD_TOPIC` message to `/mavros/setpoint_velocity/cmd_vel_unstamped` message.

Additionally, for visualization purposes, the following topics are also published:

- `TRAJECTORY_TOPIC` (specified in `config.py`): visualization of the trajectory endpoints, type `visualization_msgs/MarkerArray`, estimated roughly from the motion primitives library, the robot's initial state, and the [first-order dynamics models](https://github.com/ntnu-arl/ORACLE/wiki/Parameters#visualization).
- `filtered_image`: depth image after pre-processing step to fill in missing depth pixels (only when [USE_D455_HOLE_FILLING = False](https://github.com/ntnu-arl/ORACLE/wiki/Parameters#use-image-pre-processing-step-in-the-real-robot))

## Behavior Tree of The Planner

We realized a _very naive_ implementation of the Behavior Tree for the navigation task in the `config.py`. The overview of this Behaviour Tree is illustrated in the figure below.

![behavior_tree](images/behavior_tree.png)

### Deadend action

<img src="images/deadend_action.png" alt="deadend" width="450"/>

### Reach-goal action

<img src="images/reach_goal_action.png" alt="reach_goal" width="450"/>

### Goal_dir_service action

<img src="images/goal_dir_action.png" alt="goal_dir" width="450"/>

### Timeout action

<img src="images/timeout_action.png" alt="timeout" width="450"/>