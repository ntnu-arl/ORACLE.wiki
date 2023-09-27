To demonstrate the use of our methods, multiple demo scenarios involving the Learning-based Micro Flyer (LMF) aerial robot have been created in simulation. It is noted that our provided weights are trained with the depth image and detection mask having the resolution of $480 \times 270$ and field of view of $[87,58]^\circ$

Make sure that the [installation instructions](Installation) have been followed and the workspace is built.

For all simulations, you can see the network prediction visualized in rviz by setting `rviz_en` to `true` in [rmf_sim.launch](https://github.com/ntnu-arl/lmf_gazebo_models/blob/main/rmf_sim/launch/rmf_sim.launch#L9). The green markers correspond to the estimated trajectory endpoints of safe action sequences while the blue marker denotes the estimated trajectory endpoint of the chosen action sequence.

<img src="images/rviz_markers.png" alt="rviz_markers" width="350"/>

## Simulation 1: ORACLE in obstacle-filled corridors in Gazebo

![gazebo_corridor](images/gazebo_corridor_env.png)

In the `config.py` file, set the following parameters
```
PLANNING_TYPE = 0
EVALUATE_MODE = True
RUN_IN_SIM = True
```

If using CPN's Tensorflow model for inference, set `COLLISION_USE_TENSORRT = False` and update the path to the weight files (.hdf5 files) in `CPN_TF_CHECKPOINT_PATH`.

If using CPN's TensorRT model for inference (highly recommended since it will speed up the inference!), set `COLLISION_USE_TENSORRT = True` and update the path to the weight folders (containing .trt files) in `CPN_TRT_CHECKPOINT_PATH`. You can follow the instructions here [Link](https://github.com/ntnu-arl/ORACLE/wiki/Training#5-optimize-the-network-for-inference-speed-with-tensorrt-optional) to convert the provided .hdf5 files to .trt files. **Note**: for multi-GPU systems, you may need to `export CUDA_VISIBLE_DEVICES=0` to run TensorRT, otherwise you can get some runtime errors.

We provide 2 example config files, `config_gazebo_corridor_oracle_naive.py` (Tensorflow inference + 1 CPN + no Unscented Transform) and `config_gazebo_corridor_oracle.py` (TensorRT inference + Deep Ensembles + Unscented Transform), for this simulation in the `config_files` folder. You can just copy-paste their contents to `config.py`.

Change the `world_file` argument in `rmf_sim.launch` to choose the testing environment. We provide some testing environments in `rmf_sim/worlds/new_3_5m_5m_env[i].world`. An indicative environment is visualized in the above figure and has dimensions of $\text{width} \times \text{length} \times \text{height} = 60\times 100 \times 9~\textrm{m}$. Each such environment consists of two parts: the first part contains multiple cylinder-like obstacles with a diameter of about $1~\textrm{m}$, distributed according to a Poisson disc sampling with a density of $\delta_1=3.5~\textrm{m}$, and the second part includes obstacles with different shapes, also following a Poisson disc sampling with a density of $\delta_2=5~\textrm{m}$.

Run in one terminal (NOT in `conda` virtual environment)
```
roslaunch rmf_sim rmf_sim.launch
```

In another terminal, run
```
# conda activate oracle_env
source PATH_TO_lmf_sim_ws/devel/setup.bash
source PATH_TO_ros_stuff_ws/devel/setup.bash # only if your ROS version < Noetic
python evaluate/evaluate.py
```

Wait until you see the green text `START planner` printed out in the second terminal, then call the service to start the planner
```
rosservice call /start_planner "{}"
```

## Simulation 2: seVAE-ORACLE in obstacle-filled corridors in Gazebo

In the `config.py` file, set the following parameters
```
PLANNING_TYPE = 1
EVALUATE_MODE = True
RUN_IN_SIM = True
```

If using CPN's Tensorflow model for inference, set `COLLISION_USE_TENSORRT = False` and update the path to the weight files (.hdf5 files) in `seVAE_CPN_TF_CHECKPOINT_PATH`.

If using CPN's TensorRT model for inference (highly recommended since it will speed up the inference!), set `COLLISION_USE_TENSORRT = True` and update the path to the weight folders (containing .trt files) in `seVAE_CPN_TRT_CHECKPOINT_PATH`. You can follow the instructions here [Link](https://github.com/ntnu-arl/ORACLE/wiki/Training#5-optimize-the-network-for-inference-speed-with-tensorrt-optional) to convert the provided .hdf5 files to .trt files. **Note**: for multi-GPU systems, you may need to `export CUDA_VISIBLE_DEVICES=0` to run TensorRT, otherwise you can get some runtime errors.

We provide example config files, `config_gazebo_corridor_sevae_oracle_naive.py` (Tensorflow inference + no Ensemble or Unscented Transform) and `config_gazebo_corridor_sevae_oracle.py` (TensorRT inference + Deep Ensembles + Unscented Transform), for this simulation in the `config_files` folder. You can just copy-paste their contents to `config.py`.

Run in one terminal (NOT in `conda` virtual environment)
```
roslaunch rmf_sim rmf_sim.launch
```

In another terminal, run the seVAE node
```
# conda activate oracle_env
cd PATH_TO_lmf_sim_ws/src/planning/sevae/sevae/inference/src
python vae_node.py --sim=True
```

In a separate terminal, execute the CPN node
```
# conda activate oracle_env
source PATH_TO_lmf_sim_ws/devel/setup.bash
source PATH_TO_ros_stuff_ws/devel/setup.bash # only if your ROS version < Noetic
python evaluate/evaluate.py
```

Wait until you see the green text `START planner` printed out in the second terminal, then call the service to start the planner
```
rosservice call /start_planner "{}"
```

**Note**: you can view the `\decoded_image` topic in RViz to see the reconstructed image from seVAE decoder.

## Simulation 3: ORACLE in Flightmare environments

[Flightmare](https://github.com/uzh-rpg/flightmare) is a quadrotor simulator developed by the RPG lab at the University of Zurich. It consists of two main components: a configurable rendering engine built on Unity and a flexible physics engine for dynamics simulation. Here, we evaluate our methods in the forest and object-filled environments provided by Flightmare, as illustrated below.

![flightmare_env](images/flightmare_env.png)

### Setup Flighmare repo
Follow the instructions here [Link](https://github.com/ntnu-arl/agile_autonomy/tree/oracle_integrate) to create and build the workspace for agile_autonomy. 

**Note**: 
- please use the branch `oracle_integrate` of `agile_autonomy` to interface Flightmare with ORACLE. We modify the original `agile_autonomy` code base to collect more flight metrics and add noise to the ground-truth depth image and the robot's velocity estimate, as well as increase the default test trajectory length.
```
git clone git@github.com:ntnu-arl/agile_autonomy.git -b oracle_integrate
```

- As mentioned [here](https://github.com/uzh-rpg/agile_autonomy/issues/66), you need to install Open3D v0.9.0 to build `agile_autonomy` workspace successfully.

### Launch Flightmare

To launch Flightmare, open a terminal and type
```
cd agile_autonomy_ws
source catkin_aa/devel/setup.bash
roslaunch agile_autonomy simulation_oracle.launch
```

### Setup and launch ORACLE
In the `config.py` file, set the following parameters
```
PLANNING_TYPE = 0
EVALUATE_MODE = True
RUN_IN_SIM = True
SIM_USE_FLIGHTMARE = True
SIM_DEPTH_TOPIC = '/delta/agile_autonomy/unity_depth'
```

We provide example config files, `config_flightmare_oracle_naive.py` (Tensorflow inference + no Ensemble or Unscented Transform) and `config_flightmare_oracle.py` (TensorRT inference + Ensemble + Unscented Transform), for this simulation in the `config_files` folder. You can just copy-paste their contents to `config.py`.

**Note**: Please change the `EXPERT_FOLDER` in `config.py` to match the path to the `agile_autonomy/data_generation/data/` folder in your system.

To launch ORACLE, open another terminal and run
```
# conda activate oracle_env
source PATH_TO_lmf_sim_ws/devel/setup.bash
source PATH_TO_ros_stuff_ws/devel/setup.bash # only if your ROS version < Noetic
python evaluate/evaluate.py
```

Lastly, call the service to start the planner as in [Simulation 1](https://github.com/ntnu-arl/ORACLE/wiki/Demo#simulation-1-oracle-in-obstacle-filled-corridors-in-gazebo).

### How to run ORACLE with Semi Global Matching (SGM) depth images in Flightmare

To use ORACLE with the SGM depth images, update in `config.py`
```
SIM_DEPTH_TOPIC = '/delta/agile_autonomy/sgm_depth'
```

Moreover, in `agile_autonomy/data_generation/agile_autonomy/parameters/flightmare_oracle.yaml`, update
```
perform_sgm: true
```

### How to vary the Flightmare environments

* To spawn objects instead of trees in Flightmare, in `agile_autonomy/data_generation/agile_autonomy/parameters/flightmare_oracle.yaml`, edit
```
unity:
  spawn_trees: false
  spawn_objects: true
```

* To change the spacing of obstacles in Flightmare, update the `SPACING` variable in `config.py`.

## Simulation 4: seVAE-ORACLE in Flightmare environments

To set up and launch Flightmare, please follow the instructions in [Simulation 3](https://github.com/ntnu-arl/ORACLE/wiki/Demo#simulation-3-oracle-in-flightmare-environments).

### Setup and launch seVAE-ORACLE
In the `config.py` file, set the following parameters
```
PLANNING_TYPE = 1
EVALUATE_MODE = True
RUN_IN_SIM = True
SIM_USE_FLIGHTMARE = True
```

We provide example config files, `config_flightmare_sevae_oracle_naive.py` (Tensorflow inference + no Ensemble or Unscented Transform) and `config_flightmare_sevae_oracle.py` (TensorRT inference + Ensemble + Unscented Transform), for this simulation in the `config_files` folder. You can just copy-paste its content to `config.py`.

**Note**: Please change the `EXPERT_FOLDER` in `config.py` to match the path to the `agile_autonomy/data_generation/data/` folder in your system.

In another terminal, run the seVAE node
```
# conda activate oracle_env
cd PATH_TO_lmf_sim_ws/src/planning/sevae/sevae/inference/src
python vae_node.py --sim=True --sim_use_flightmare=True
```

In a separate terminal, execute the CPN node
```
# conda activate oracle_env
source PATH_TO_lmf_sim_ws/devel/setup.bash
source PATH_TO_ros_stuff_ws/devel/setup.bash # only if your ROS version < Noetic
python evaluate/evaluate.py
```

Lastly, call the service to start the planner as in [Simulation 1](https://github.com/ntnu-arl/ORACLE/wiki/Demo#simulation-1-oracle-in-obstacle-filled-corridors-in-gazebo).

### How to run seVAE-ORACLE with Semi Global Matching (SGM) depth images in Flightmare

To use seVAE-ORACLE with the SGM depth images, please update the depth image topic [here](https://github.com/ntnu-arl/sevae/blob/f7c6e680860e679f3f72ef07f9cb30540c302b26/sevae/inference/src/vae_node.py#L40)

Moreover, in `agile_autonomy/data_generation/agile_autonomy/parameters/flightmare_oracle.yaml`, update
```
perform_sgm: true
```

### How to vary the Flightmare environments

Please check [Simulation 3](https://github.com/ntnu-arl/ORACLE/wiki/Demo#simulation-3-oracle-in-flightmare-environments).

## Simulation 5: A-ORACLE in art gallery environments in Gazebo

<img src="images/gazebo_gallery_env.png" alt="gallery_env" width="600"/>

In this simulation, we deploy A-ORACLE in art gallery environments for the visually attentive navigation task, as can be seen in sub-figure 1 above. A visual saliency detection method [Link](https://github.com/GeeeG/VOCUS2/tree/master) is deployed to provide the detection mask for A-ORACLE (intrinsic motivation). The onboard RGB images and the corresponding detection masks are given in sub-figures 2-3b,c; 4a,b above. Both the CPN and the IPN will be utilized in this experiment to determine the best action sequence. The predictions of A-ORACLE in some indicative scenarios are described in sub-figure 2-3a. We provide the world files of art gallery environments with different density levels (sparse, average, dense) in `rmf_sim/worlds/sim_vsep_..._env.world`, please update the `world_file` argument in `rmf_sim_saliency.launch` to choose the testing environment.

In the `config.py` file, set the following parameters
```
PLANNING_TYPE = 2
EVALUATE_MODE = True
RUN_IN_SIM = True
```

For choosing the inference type of CPN, please check [Simulation 1](https://github.com/ntnu-arl/ORACLE/wiki/Demo#simulation-1-oracle-in-obstacle-filled-corridors-in-gazebo).

If using IPN's Tensorflow model for inference, set `INFOGAIN_USE_TENSORRT = False` and update the path to the weight file (.hdf5 files) in `IPN_TF_CHECKPOINT_PATH`.

If using IPN's TensorRT model for inference (highly recommended since it will speed up the inference!), set `INFOGAIN_USE_TENSORRT = True` and update the path to the weight folder (containing .trt files) in `IPN_TRT_CHECKPOINT_PATH`. You can follow the instructions here [Link](https://github.com/ntnu-arl/ORACLE/wiki/Training#5-optimize-the-network-for-inference-speed-with-tensorrt-optional) to convert the provided .hdf5 files to .trt files. **Note**: for multi-GPU systems, you may need to `export CUDA_VISIBLE_DEVICES=0` to run TensorRT, otherwise you can get some runtime errors.

We provide example config files, `config_gazebo_gallery_a_oracle_naive.py` (Tensorflow inference + no Ensemble or Unscented Transform) and `config_gazebo_gallery_a_oracle.py` (TensorRT inference + Deep Ensembles + Unscented Transform), for this simulation in the `config_files` folder. You can just copy-paste their contents to `config.py`.

Additionally, please enable (uncomment) the RGB camera_macro [here](https://github.com/ntnu-arl/lmf_gazebo_models/blob/main/rmf_sim/rotors/urdf/delta.gazebo#L49-L72).

Run in one terminal (NOT in `conda` virtual environment)
```
roslaunch rmf_sim rmf_sim_saliency.launch
```

Optionally, for visualization of the waypoints, type (remember to update the path to the waypoint file in the script)
```
python visualize/waypoint_publisher_gallery.py
```

In another terminal, run
```
# conda activate oracle_env
source PATH_TO_lmf_sim_ws/devel/setup.bash
source PATH_TO_ros_stuff_ws/devel/setup.bash # only if your ROS version < Noetic
python evaluate/evaluate.py
```

Lastly, call the service to start the planner as in [Simulation 1](https://github.com/ntnu-arl/ORACLE/wiki/Demo#simulation-1-oracle-in-obstacle-filled-corridors-in-gazebo).

## Simulation 6: A-ORACLE in subway environments in Gazebo

![subway_env](images/gazebo_subway_env.png)

In this simulation, we deploy A-ORACLE in subway environments for the visually attentive navigation task. YOLO object detection method [Link](https://pjreddie.com/darknet/yolo/) is deployed to provide the detection mask for A-ORACLE (extrinsic motivation). Both the CPN and the IPN will be utilized in this experiment to determine the best action sequence. We provide the world files of subway environments where the objects of interest (red backpacks in this case) are placed randomly in `rmf_sim/worlds/urban_station_red_env....world`, please update the `world_file` argument in `rmf_sim.launch` to choose the testing environment. An indicative environment as well as the resulting path from A-ORACLE are visualized in the above figure.

In the `config.py` file, set the following parameters
```
PLANNING_TYPE = 2
EVALUATE_MODE = True
RUN_IN_SIM = True
```

Please follow the instructions in [Simulation 1](https://github.com/ntnu-arl/ORACLE/wiki/Demo#simulation-1-oracle-in-obstacle-filled-corridors-in-gazebo) and [Simulation 5](https://github.com/ntnu-arl/ORACLE/wiki/Demo#simulation-5-a-oracle-in-gallery-environments-in-gazebo) to choose the inference type for CPN and IPN.

We provide example config files, `config_gazebo_subway_a_oracle_naive.py` (Tensorflow inference + no Ensemble or Unscented Transform) and `config_gazebo_subway_a_oracle.py` (TensorRT inference + Deep Ensembles + Unscented Transform), for this simulation in the `config_files` folder. You can just copy-paste their contents to `config.py`.

Additionally, please enable (uncomment) the RGB camera_macro [here](https://github.com/ntnu-arl/lmf_gazebo_models/blob/main/rmf_sim/rotors/urdf/delta.gazebo#L49-L72).

For running YOLO, please download the YOLO weight file from this [Link](https://drive.google.com/file/d/1NwWFtieJOcdtLECwzlA2eS_qN96iyXfB/view?usp=sharing) and place it in `darknet_ros/darknet_ros/yolo_network_config/weights/` folder. This is the weight that is trained for the DARPA Subterranean
Challenge by Team CERBERUS [Link](https://www.science.org/doi/10.1126/scirobotics.abp9742).

Run in one terminal (NOT in `conda` virtual environment)
```
roslaunch rmf_sim rmf_sim.launch
```

In another terminal, launch the YOLO node
```
roslaunch darknet_ros darknet_ros.launch
```

In a separate terminal, type
```
# conda activate oracle_env
source PATH_TO_lmf_sim_ws/devel/setup.bash
source PATH_TO_ros_stuff_ws/devel/setup.bash # only if your ROS version < Noetic
python evaluate/evaluate.py
```

Lastly, call the service to start the planner as in [Simulation 1](https://github.com/ntnu-arl/ORACLE/wiki/Demo#simulation-1-oracle-in-obstacle-filled-corridors-in-gazebo).

## Let's make some noise!
To evaluate the performance of the methods with velocity and/or depth image noise, you can set [these parameters](https://github.com/ntnu-arl/ORACLE/wiki/Parameters#noise-parameters) in `config.py`.

## Using custom world
Any world file compatible with Gazebo can be used with the simulation setup as follows:
- Add the following line to the world file:
    ```xml
    <plugin filename="librotors_gazebo_ros_interface_plugin.so" name="ros_interface_plugin"/>
    ```
- Additionally, inside the `physics` tag of the world file, add [these lines](https://github.com/ntnu-arl/lmf_gazebo_models/blob/main/rmf_sim/worlds/new_3_5m_5m_env1.world#L208-L210)
    ```xml
    <max_step_size>0.005</max_step_size>
    <real_time_factor>1.0</real_time_factor>
    <real_time_update_rate>200</real_time_update_rate>
    ```

- Set the `world_file` parameter in the launch file as done [here](https://github.com/ntnu-arl/lmf_gazebo_models/blob/main/rmf_sim/launch/rmf_sim.launch#L16).
- Append the path to the models used in the world to the `GAZEBO_MODEL_PATH` as done [here](https://github.com/ntnu-arl/lmf_gazebo_models/blob/main/rmf_sim/launch/rmf_sim.launch#L13).