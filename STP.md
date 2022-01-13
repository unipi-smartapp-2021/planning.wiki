The **S**hort **T**erm **P**lanning is a core module of the planning component. Its aim is to compute and minimize the error between the current car position and the planned one. In order to do this, it compares the information retrieved from the Knowledge Base and the Sensors, generating a sequence of commands that will be fed to the Execution module in order to follow the optimal path.

The module is composed of two main files:
- [ROS_Stp.py](https://github.com/unipi-smartapp-2021/planning/wiki/ROS_Stp.py), the bridge between ROS and the main core module of the planner
- [Stp.py](https://github.com/unipi-smartapp-2021/planning/wiki/Stp.py), the core of the module that implements the driving mechanism.
