## Parameters for ORACLE-family of methods

### Checkpoint paths

- `CPN_TF_CHECKPOINT_PATH`: list of Tensorflow weight files for the Collision Prediction Network (CPN)
- `CPN_TRT_CHECKPOINT_PATH`: list of folders containing TRT files (need to run the [optimize scripts](https://github.com/ntnu-arl/ORACLE/wiki/Training#5-optimize-the-network-for-inference-speed-with-tensorrt-optional) to create TRT files)
- `seVAE_CPN_TF_CHECKPOINT_PATH`: list of Tensorflow weight files for the CPN part of seVAE-ORACLE
- `seVAE_CPN_TRT_CHECKPOINT_PATH`: list of folders containing TRT files (need to run the [optimize scripts](https://github.com/ntnu-arl/ORACLE/wiki/Training#5-optimize-the-network-for-inference-speed-with-tensorrt-optional) to create TRT files)
- `IPN_TF_CHECKPOINT_PATH`: Tensorflow weight file for the Information gain Prediction Network (IPN)
- `IPN_TRT_CHECKPOINT_PATH`: the folder containing TRT files (need to run the [optimize scripts](https://github.com/ntnu-arl/ORACLE/wiki/Training#5-optimize-the-network-for-inference-speed-with-tensorrt-optional) to create TRT files)

### PLANNING PARAMS
- `PLANNING_TYPE`: 0 (end2end ORACLE), 1 (seVAE-ORACLE), 2 (A-ORACLE), 3 (Voxblox-expert)

#### ROS topics in the real robot
- `ROBOT_DEPTH_TOPIC`: the topic of depth image, type `sensor_msgs/Image`, depth unit: mm
- `ROBOT_ODOM_TOPIC`: the topic of the robot's odometry in the world frame (for calculating the unit goal vector and checking if the robot has reached the waypoints), type `nav_msgs/Odometry`
- `ROBOT_CMD_TOPIC`: the command topic, type `geometry_msgs/Twist`, containing: 3D velocity command in vehicle frame (yaw-rotated world frame) + reference yaw angle (we use `angular.z` field to save the reference yaw angle!) 
- `ROBOT_MASK_TOPIC`: the interestingness mask topic for visually attentive navigation task, type `sensor_msgs/Image`. This mask is used only when PLANNING_TYPE >= 2. The detection mask is such that each pixel of the depth image is associated with a value from 0 (lowest) to 255 (highest) based on its interestingness.
- `TRAJECTORY_TOPIC`: visualization of the trajectory endpoints, type `visualization_msgs/MarkerArray`, estimated (roughly) from the motion primitives library and the robot's initial state.
- `ROBOT_LATENT_TOPIC`: the latent_vector topic when using PLANNING_TYPE = 1, type `std_msgs/Float32MultiArray`

#### Motion Primitives Library (MPL) params
- `PLANNING_HORIZONTAL_FOV`: horizontal FOV of the MPL (in inference phase), unit: degrees
- `PLANNING_VERTICAL_FOV`: vertical FOV of the MPL (in inference phase), unit: degrees
- `STEPS_TO_REPLAN`: replan after receiving ... depth images
- `CMD_VELOCITY`: forward velocity (in the current implementation, all the primitives in the MPL have the same forward velocity though this's not a requirement of the methods)
- `NUM_VEL_X`: the number of discrete forward velocities in the MPL (only 1 is supported now)
- `NUM_VEL_Z`: the number of discrete vertical velocities in the MPL
- `NUM_YAW`: the number of discrete steering angles in the MPL

#### Inference type
- `COLLISION_USE_TENSORRT`: use the TensorRT (True) or Tensorflow (False) model for CPN
- `INFOGAIN_USE_TENSORRT`: use the TensorRT (True) or Tensorflow (False) model for IPN

#### Visualization
- `ENABLE_VISUALIZATION`: publish message for visualization of the networks' prediction in RViz
- `VISUALIZATION_MODE`: 0 (visualize only the timestamps at the end of the prediction horizon), 1 (visualize all timestamps), 3 (visualize only the timestamps at the end of the prediction horizon, for all the networks in the ensemble). The visualized positions of the robot at future timestamps are obtained by integrating the first-order approximations of the velocity controllers and the yaw controller using the below parameters:
- `ALPHA_V`: first-order approximation of the velocity controllers (obtained by discretizing the transfer function $\frac{1}{T_{vel} \times s + 1}$ with $T_{sampling} =$ `SKIP_STEP_GENERATE` $\times$ `DEPTH_TS` $\times ~0.1$)
- `ALPHA_PSI`: first-order approximation of the yaw controller (obtained by discretizing the transfer function $\frac{1}{T_{yaw} \times s + 1}$ with $T_{sampling} =$ `SKIP_STEP_GENERATE` $\times$ `DEPTH_TS` $\times ~0.1$)

**Note**: The green markers correspond to the estimated trajectory endpoints of the safe action sequences while the blue marker with an arrow denotes the estimated trajectory endpoint of the chosen action sequence.

**TODO**: add an image

#### Use image pre-processing step in the real robot?
- `USE_D455_HOLE_FILLING`: turn off (False) or on (True) the image pre-preprocessing step in the real robot to fill in the missing pixels in the real-world depth images

#### Collision cost
- `DEADEND_COL_SCORE_THRESHOLD_HIGH`: when the collision cost of the safest action sequence is greater than this threshold, a dead-end is detected and we allow the robot to _yaw in one spot_ to find a new free direction
- `DEADEND_COL_SCORE_THRESHOLD_LOW`: the robot can exit the _yaw in one spot_ mode when the collision cost of the safest action sequence is smaller than this threshold
- `TIME_WEIGHT_FACTOR`: time-step weighting factor $\lambda$ ($\lambda = 0$: every future time step in the prediction horizon is weighted the same when calculating the collision cost for each primitive, $\lambda > 0$: nearer future time steps are weighted more)
- `COLLISION_THRESHOLD`: the collision threshold $c_{th}$ (compared to the safest action sequence) to classify an action sequence as "safe". Lowering this value will lead to more conservative navigation behavior.

#### Waypoint params
- `WAYPOINT_FILE`: path to the file containing the list of waypoints (we provide some example waypoint files in the `waypoints` folder)
- `WAYPOINT_DISTANCE_THRESHOLD`: distance to check if the waypoint has been reached (only in the `x-y` plane), unit: meters
- `WAYPOINT_YAW_THRESHOLD`: yaw difference to check if the robot has finished _yaw in one spot_ action, unit: degrees
- `ALLOW_YAW_AT_WAYPOINT`: allow the robot to _yaw in one spot_ to face the next waypoint when reaching a waypoint

#### Uncertainty-aware
- `N_E`: the number of CPNs in the Deep Ensembles
- `USE_UT`: use the Unscented Transform or not

#### Noise parameters
- `USE_ADDITIVE_GAUSSIAN_IMAGE_NOISE`: simulate additive Gaussian noise on the depth image
- `USE_ADDITIVE_GAUSSIAN_STATE_NOISE`: simulate velocity noise on the robot's velocity estimate
- `IMAGE_NOISE_FACTOR`: quadratic coefficient for the depth image noise model in [Link](https://ieeexplore.ieee.org/document/8768489) (value: 0 - 0.005)
- `P_vx, P_vy, P_vz`: diagonal values of the velocity estimate's covariance matrix ($`diag([\sigma_{vx}^2, \sigma_{vy}^2, \sigma_{vz}^2])`$)

#### A-ORACLE params
- `TIMEOUT_TYPE`: timeout type for visually-attentive navigation task. switch to normal ORACLE 0 (after TIME_ALLOWED * T_STRAIGHT),
# 1: (total_time_from_prev_wp + current_dist2goal / CMD_VELOCITY) < TIME_ALLOWED * T_STRAIGHT
# 2: total_dist_from_prev_wp + current_dist2goal < TIME_ALLOWED * D_STRAIGHT
TIME_ALLOWED = 2.0 #1.7 # >= 1.0


############### DATA COLLECTION PARAMS ###############

# ROS topics in sim
SIM_DEPTH_TOPIC = '/delta/rgbd/camera_depth/depth'
SIM_ODOM_TOPIC = '/delta/odometry_sensor1/odometry'
SIM_CMD_TOPIC = '/delta/cmd_velocity'
SIM_IMU_TOPIC = '/delta/ground_truth/imu'
SIM_MASK_TOPIC = '/current_mask'
SIM_GRAYSCALE_TOPIC = '/delta/rgbd/camera_depth/camera/image_raw'
SIM_LATENT_TOPIC = '/latent_space'

# range params
MAX_RANGE = 10.0 # max range of depth image [m]
MAX_RANGE_INV = 1.0 / MAX_RANGE
RANGE_SCALE = MAX_RANGE / 255.0 # from 0-255 to 0-MAX_RANGE
RANGE_SCALE_INV = 255.0 / MAX_RANGE


HORIZONTAL_FOV = 87.0 # degrees
VERTICAL_FOV = 58.0 # degrees
DEPTH_TS = 1.0/15 # inv of depth sensor fps
THRESHOLD_DISTANCE = 0.4 # threshold distance to record data [m]
SKIP_STEP_GENERATE = 3 # number of depth images to skip before recording data
# make sure: ACTION_HORIZON * SKIP_STEP_GENERATE * DEPTH_TS * VEL_MAX <= MAX_RANGE
ACTION_HORIZON = 14 # predict the collision probabilities only after SKIP_STEP_GENERATE steps
STEPS_TO_REGENERATE = SKIP_STEP_GENERATE * ACTION_HORIZON # number of depth images after which a new trajectory is generated

VEL_MAX = MAX_RANGE / (ACTION_HORIZON * SKIP_STEP_GENERATE * DEPTH_TS) # m/s
MIN_CMD_APPEND = np.array([0.0, 0.0, -VEL_MAX, -np.deg2rad(HORIZONTAL_FOV/2)])
MAX_CMD_APPEND = np.array([VEL_MAX, 0.0, VEL_MAX, np.deg2rad(HORIZONTAL_FOV/2)])


############### TRAINING AND OPTIMIZING PARAMS ###############
TRAIN_INFOGAIN = False
EVALUATE_MODE = True # only used when RUN_IN_SIM = True

DROPOUT_KEEP_RATE = 0.5 # dropout layer at the end of Dronet (during training)

# input shape
ACTION_SHAPE_EVALUATE = 3 # [velocity_x, velocity_z, steering_angle]
ACTION_SHAPE = 4 # [velocity_x, velocity_y, velocity_z, steering_angle]
STATE_INPUT_SHAPE = 6 # [vx, vy, vz, yaw_rate, roll, pitch]
PCA_NUM = 3 # TODO remove this
DI_SHAPE = (270, 480, 1)
DI_WITH_MASK_SHAPE = (DI_SHAPE[0], DI_SHAPE[1], DI_SHAPE[2] + 1)
SKIP_STEP_INFERENCE_INFOGAIN = 2 #4 # only evaluate once after ... steps for infogain network
ACTION_HORIZON_INFERENCE_INFOGAIN = int((ACTION_HORIZON-1)/SKIP_STEP_INFERENCE_INFOGAIN) + 1
# tensorRT add_gather and add_slice in Xavier NX return error when horizon <= 3 !!!!

# seVAE latent vector
DI_LATENT_SIZE = 128

############### OTHER PARAMS ###############
# sensor queue size
DI_QUEUE_LEN = 1 # capacity of di_queue
ODOM_QUEUE_LEN = 10 # capacity of odom_queue

# depth to pcl
# from /d455/depth/image_rect_raw
DEPTH_CX = 240.932861328125
DEPTH_CY = 137.50704956054688
DEPTH_FX = 240.9515380859375
DEPTH_FY = 240.9515380859375

# TF camera-body
CAM_PITCH = 0 # degrees, positive: pitch down, negative: pitch up
R_BC = np.array([[np.cos(np.deg2rad(CAM_PITCH)), 0, np.sin(np.deg2rad(CAM_PITCH))], 
                [0, 1, 0], 
                [-np.sin(np.deg2rad(CAM_PITCH)), 0, np.cos(np.deg2rad(CAM_PITCH))]]) @ \
        np.array([[0, 0, 1], 
                [-1, 0, 0], 
                [0, -1, 0]]) # assuming depth camera only pitches up/down
t_BC = np.array([[0.09], [0.04], [0.024]])

# simulated evaluation's params
NUM_EPISODES_EVALUATE = 100
EPISODE_TIMEOUT = 100 # seconds
MAX_INITIAL_X = 0.0 #2.5 # meters
MAX_INITIAL_Y = 0.0 #9.5 # meters
MAX_INITIAL_Z = 1.0 # meters
MAX_INITIAL_YAW = 0.0 #-180 # degrees
MIN_INITIAL_X = 0.0 #2.5 # meters
MIN_INITIAL_Y = 0.0 #9.5 # meters
MIN_INITIAL_Z = 1.0 # meters
MIN_INITIAL_YAW = 0.0 #-180.0 # degrees

# simulated params in Flightmare (only used when SIM_USE_FLIGHTMARE = True): match config from agile_autonomy
SIM_USE_FLIGHTMARE = False # only used when RUN_IN_SIM = True
SPACING = 4.5 # space btw trees or objects
# for comparison with Agile, need to be the same as test_time/spacings param in agile_autonomy/planner_learning/config/test_settings.yaml 
UNITY_START_POS = [-20.,20.,0.,0] # x-y-z-yaw, ignore MAX_INITIAL_..., MIN_INITIAL_... above
TAKEOFF_HEIGHT = 2.0 # the same as /hummingbird/autopilot/optitrack_start_height
CRASHED_THR = 0.18
# NOTE: change the following path to point to agile_autonomy/data_generation/data/ folder in your system
EXPERT_FOLDER = '/home/students/workspaces/agile_autonomy_ws/catkin_aa/src/agile_autonomy/data_generation/data/'