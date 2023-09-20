To demonstrate the use of our methods, multiple demo scenarios involving the Learning-based Micro Flyer (LMF) aerial robot have been created in simulation.

Make sure that the [installation instructions](Installation) have been followed and the workspace is built.

For all simulations, you should see the network prediction visualized in rviz (remember to set `rviz_en` to `true` in `rmf_sim.launch`). The green markers correspond to the estimated trajectory endpoints of safe action sequences while the blue marker with an arrow denotes the estimated trajectory endpoint of the chosen action sequence.

TODO: add the image of CPN prediction (from IJRR)

## Simulation 1: ORACLE in obstacle-filled corridors in Gazebo

TODO: add the image of the corridor (from IJRR)

In the `config.py` file, set the following parameters
```
PLANNING_TYPE = 0
EVALUATE_MODE = True
RUN_IN_SIM = True
```

If using Tensorflow model for inference, set `COLLISION_USE_TENSORRT = False` and update the path to the weight files (.hdf5 files) in `CPN_TF_CHECKPOINT_PATH`.

If using TensorRT model for inference (highly recommended since it will speed up the inference!), set `COLLISION_USE_TENSORRT = True` and update the path to the weight folders (containing .trt files) in `CPN_TRT_CHECKPOINT_PATH`. You can follow the instructions here [Link](https://github.com/ntnu-arl/ORACLE/wiki/Training#5-optimize-the-network-for-inference-speed-with-tensorrt-optional) to convert the provided .hdf5 files to .trt files. **Note**: for multi-GPU systems, you may need to `export CUDA_VISIBLE_DEVICES=0` to run TensorRT, otherwise you can get some runtime errors.

We provide the `config_gazebo_corridor_oracle.py` for this simulation in the `config_files` folder, you can just copy-paste its content to `config.py`.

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

If using Tensorflow model for inference, set `COLLISION_USE_TENSORRT = False` and update the path to the weight files (.hdf5 files) in `seVAE_CPN_TF_CHECKPOINT_PATH`.

If using TensorRT model for inference (highly recommended since it will speed up the inference!), set `COLLISION_USE_TENSORRT = True` and update the path to the weight folders (containing .trt files) in `seVAE_CPN_TRT_CHECKPOINT_PATH`. You can follow the instructions here [Link](https://github.com/ntnu-arl/ORACLE/wiki/Training#5-optimize-the-network-for-inference-speed-with-tensorrt-optional) to convert the provided .hdf5 files to .trt files. **Note**: for multi-GPU systems, you may need to `export CUDA_VISIBLE_DEVICES=0` to run TensorRT, otherwise you can get some runtime errors.

We provide the `config_gazebo_corridor_sevae_oracle.py` for this simulation in the `config_files` folder, you can just copy-paste its content to `config.py`.

Run in one terminal (NOT in `conda` virtual environment)
```
roslaunch rmf_sim rmf_sim.launch
```

In another terminal, run the seVAE node (TODO: check with Mihir K)
```
# conda activate ???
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

## Simulation 3: ORACLE in Flightmare environments

## Simulation 4: seVAE-ORACLE in Flightmare environments

## Simulation 5: A-ORACLE in gallery environments in Gazebo

## Simulation 6: A-ORACLE in subway environments in Gazebo
Download the YOLO weight file from this [Link](https://drive.google.com/file/d/1NwWFtieJOcdtLECwzlA2eS_qN96iyXfB/view?usp=sharing) and place it in `darknet_ros/darknet_ros/yolo_network_config/weights/` folder