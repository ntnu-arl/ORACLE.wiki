From a high-level standpoint, the planner consists of a core planning module (`evaluate.py` script) and ROS-dependent environment wrappers (`rotors_wrapper.py` for Gazebo-RotorS simulator, `flightmare_wrapper.py` for Flightmare simulator, and `realtime_ros_wrapper_infogain_ardupilot.py` for running in [LMF hardware](https://github.com/ntnu-arl/lmf_gazebo_models#details))

## Input Interface

The list of waypoints is specified in ``

The following services can be used to interact with the planner:
